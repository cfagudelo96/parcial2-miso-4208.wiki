# Parcial 2 de Pruebas Automáticas (MISO-4208)
## Estrategia de pruebas
### Descripción de la aplicación
La aplicación sobre la cual se desarrollará una suite de pruebas de regresión se llama Mileage. Esta es una aplicación sencilla que busca permitir a los usuarios mantener un seguimiento del rendimiento de combustible en distintos vehículos con facilidad.

Esta aplicación es una aplicación Android nativa. Actualmente se encuentra en su versión 3.1.1 y fue actualizada por última vez el 18 de mayo del 2012. Desafortunadamente no contamos con el código fuente original de la aplicación, lo cual puede limitar en cierto modo el diseño de las pruebas a ejecutar sobre la aplicación.

Dado información crucial de la aplicación se encuentra en el AndroidManifest.xml de la misma, surge la necesidad de tener acceso a éste. Gracias a Fernando Arruza, se obtuvo una herramienta capaz de realizar ingeniería inversa a la aplicación cerrada permitiendo acceder al AndroidManifest.xml. Una vez con éste, se determinó lo siguiente:
* La aplicación solicita los siguientes permisos:
    * android.permission.ACCESS_COARSE_LOCATION: Permite a la aplicación conocer la ubicación del usuario.
    * android.permission.WRITE_EXTERNAL_STORAGE: Permite a la aplicación hacer operaciones de escritura en almacenamiento externo.
    * android.permission.VIBRATE: Permite a la aplicación hacer vibrar el celular.
* La aplicación cuenta con al menos 49 Activities.
* La aplicación cuenta con 2 servicios registrados.
* La aplicación cuenta con dos receivers
  
### Presupuesto
Para el desarrollo de la suite de pruebas automáticas se designará un presupuesto de 22 horas hombre y 80 horas máquina para la ejecución de pruebas.

### Tipos de pruebas a implementar
Teniendo en cuenta que esta aplicación es una aplicación Android, empiezo por considerar únicamente los siguientes tipos de pruebas:
* Random testing.
* Pruebas End to End con BDT.
* Visual regression testing.

Esto se debe a que fueron estos más que todo los tipos de pruebas automáticas que desarrollamos en el curso para aplicaciones Android.

## Implementación
### Implementación de Random Testing
Para la implementación de Random Testing se desarrolló el siguiente plan de acción:
1. Instalar Android Studio junto con sus dependencias (por un cambio de ambiente de desarrollo se tuvo que realizar esta actividad de nuevo).
2. Instalar un emulador apropiado para la versión de Android máxima soportada en la aplicación bajo pruebas. Desafortunadamente, el AndroidManifest desempaquetado con ingeniería inversa no indicaba en ninguna parte la versión de Android para la cual la aplicación está desarrollada, por lo que se decidió instalar Android 5.1 (Lollipop) como emulador.
3. Encontrar un mecanismo de realizar el siguiente procedimiento de forma automatizada:
    1. Desinstalar la versión presente de la aplicación en el emulador.
    2. Instalar una de las versiones del APK mutante del cual se deseen hacer pruebas random.
    3. Ejecutar un monkey sobre el mutante.
    4. Identificar si la ejecución terminó normalmente u ocurrió un error inesperado. Si ocurrió un error inesperado anotar el error y la semilla de la ejecución.
4. Crear un script que por mutante ejecute cierto número de veces el proceso anterior.

Los pasos 1 y 2 se realizaron manualmente en el computador en el que se realizarán las ejecuciones. El punto 3 se realizó de la siguiente forma:

Primero se encontró que el comando para desinstalar aplicaciones del ADB es `adb uninstall <app package name>`, así que en el caso del presente parcial el comando correspondiente es `adb uninstall com.evancharlton.mileage`. Se encontró además que el comando para instalar la aplicación es `adb install -r <apk path>`.

Al tratar de realizar la instalación con el comando dado, se obtuvo el error `Failure [INSTALL_PARSE_FAILED_NO_CERTIFICATES]`. Este error se obtiene cuando la aplicación es editada sin volver a firmar el .apk de la misma.

Buscando en la documentación de Android se encontró la forma de firmar un .apk desde la consola de comandos. Entonces el proceso de ejecución de random-testing fue modificado de forma tal que antes de instalar el apk por medio del adb se firmara el apk a instalar.

Mientras se realizaba el script de instalación de los apks en el emulador, me di cuenta de que el comando de instalación se encargada de sobreescribir la aplicación si esta ya existía, por lo que el desinstalar el previo apk resultó ser un paso innecesario.

Después de lograr que el proceso se ejecutara automáticamente, pensé que la mejor forma de registrar los errores encontrados por los monkeys sería guardar el número del mutanto junto con los logs de ejecución y la semilla en una base de datos no relacional. Fue difícil identificar automáticamente si el monkey había encontrado un error en su ejecución, puesto que el proceso terminaba con código 0 (success) siempre y no había stderr en el log de la consola. Es por esto que se buscó la línea de el stdout que indica el número de eventos que se pudieron inyectar, si era menor o distinto al esperado se registraba el error.

El script resultante para ejecutar el random testing fue el siguiente:
```
(function() {
  const shelljs = require('shelljs');
  const mongoose = require('mongoose');

  mongoose.connect('mongodb://localhost:27017/parcial2', { useNewUrlParser: true });

  const db = mongoose.connection;

  db.once('open', async function () {
    const randomTestingErrorSchema = new mongoose.Schema({
      mutant: { type: Number, required: true },
      log: { type: String, required: true },
      seed: { type: Number, required: true }
    });

    const RandomTestingError = mongoose.model('RandomTestingError', randomTestingErrorSchema);

    const mutantsFolder = '/Users/cfagudelo/Documents/Projects/parcial2';
    const adbFolder = '/Users/cfagudelo/Library/Android/sdk/platform-tools';
    const apksignerFolder = '/Users/cfagudelo/Library/Android/sdk/build-tools/28.0.3';
    const keystore = `${apksignerFolder}/mykeystore.keystore`

    const appPackageName = 'com.evancharlton.mileage';
    const apkName = `${appPackageName}_3110.apk`

    const numberOfExecutions = 5;
    const numberOfEvents = 5000;
    const numberOfMutants = 5000;

    function getMutantFolder(index) {
      return `${mutantsFolder}/${appPackageName}-mutant${index}`;
    }

    function mutantFolderExists(mutantFolder) {
      return shelljs.test('-d', mutantFolder);
    }

    function signMutantApk(mutantFolder) {
      shelljs.exec(`${apksignerFolder}/apksigner sign --ks ${keystore} --ks-pass pass:123456 --key-pass pass:123456 --out ${mutantFolder}/signed.apk ${mutantFolder}/${apkName}`);
    }

    function uninstallApp() {
      shelljs.exec(`${adbFolder}/adb uninstall ${appPackageName}`);
    }

    function installMutantApk(mutantFolder) {
      signMutantApk(mutantFolder);
      shelljs.exec(`${adbFolder}/adb install -r ${mutantFolder}/signed.apk`);
    }

    async function runMonkey(mutant) {
      const seed = Math.floor(Math.random() * 100000000) + 1
      const execution = shelljs.exec(`${adbFolder}/adb shell monkey -p ${appPackageName} -s ${seed} --kill-process-after-error ${numberOfEvents}`);
      if (executionHadErrors(execution)) {
        await new RandomTestingError({ mutant: mutant, log: execution.stdout, seed: seed }).save();
      }
    }

    function executionHadErrors(execution) {
      const eventsInjectedText = execution.stdout.match(new RegExp(/Events injected: (\d+)(\D*|$)/));
      if (!eventsInjectedText || eventsInjectedText.length < 1 || isNaN(eventsInjected[1])) return true;
      const eventsInjected = parseInt(eventsInjectedText[1]);
      return eventsInjected != numberOfEvents;
    }

    for (let k = 0; k < numberOfExecutions; k++) {
      for (let i = 0; i < numberOfMutants; i++) {
        const mutantFolder = getMutantFolder(i);
        if (mutantFolderExists(mutantFolder)) {
          installMutantApk(mutantFolder);
          runMonkey(i);
          uninstallApp();
        }
      }
    }
    process.exit();
  });
})();
```

Desafortunadamente Mongoose no estaba guardando, por razones desconocidas, los errores, así que se decidió guardarlos en archivos de texto. Tras decidir esto el script fue modificado.

Se resalta en el script el hecho de que cada mutante recibe una ejecución de random testing 5 veces. Esto se debe a que se reconoce que una sola ejecución de random testing puede resultar insuficiente para identificar defectos, dada la naturaleza de este tipo de pruebas.

### Implementación BDT
Decidí hacer uso de Calabash para la ejecución de pruebas BDT. Para este propósito decidí que la forma en la que debería hacer pruebas BDT sería la siguiente:
1. Instalar Ruby y las gemas necesarias para la ejecución de Calabash.
2. Crear un conjunto de pruebas BDT realizadas a partir del APK baseline.
3. Crear un script que ejecute las pruebas realizadas para el APK baseline en cada uno de los mutantes. El script deberá además guardar el registro de fallo de ejecución de la prueba en caso de que llegue a fallar denotando cuál fue el mutante que falló y guardando el log que da Calabash en una prueba no exitosa.
4. Ejecutar el script y obtener los resultados.

El primer paso resultó un poco tedioso puesto que no es claro la versión de Ruby que requiere Calabash para su correcto funcionamiento. Para el segundo paso se empezó únicamente con una prueba para poder validar el funcionamiento correcto de los demás pasos, además, para automatizar la ejecución de este paso se decidió crear un script de Ruby que hiciera el proceso. El script desarrollado es el siguiente:

```
require 'open3'

BASELINE_APK =
  '/Users/cfagudelo/Documents/Projects/parcial2/baseline/com.evancharlton.mileage_3110.apk'.freeze
ADB_FOLDER = '/Users/cfagudelo/Library/Android/sdk/platform-tools'.freeze

APP_PACKAGE_NAME = 'com.evancharlton.mileage'.freeze
APP_DECODED_FOLDER = "./#{APP_PACKAGE_NAME}_3110".freeze
APK_NAME = "#{APP_PACKAGE_NAME}_3110.apk".freeze

def uninstall_app
  File.delete("./#{APK_NAME}")
end

def install_apk
  FileUtils.cp(BASELINE_APK.to_s, './')
  modify_apk_for_calabash
  system("calabash-android resign #{APK_NAME}")
end

def modify_apk_for_calabash
  system("java -jar apktool_2.3.4.jar d #{APK_NAME}")
  FileUtils.cp_r(
    './ModifiedAndroidManifest.xml',
    "#{APP_DECODED_FOLDER}/AndroidManifest.xml",
    remove_destination: true
  )
  File.delete("./#{APK_NAME}")
  system("java -jar apktool_2.3.4.jar b #{APP_DECODED_FOLDER}")
  FileUtils.cp("#{APP_DECODED_FOLDER}/dist/#{APK_NAME}", './')
  FileUtils.remove_dir(APP_DECODED_FOLDER, force: true)
end

def execute_tests
  stdout, stderr, status = Open3.capture3("calabash-android run #{APK_NAME}")
  return if status.success?

  File.open("./bdt-reports/baseline-#{Time.now.to_i}.txt", 'w') do |file|
    file.write(stdout)
    file.write(stderr)
  end
end

install_apk
execute_tests
uninstall_app
```

Decidí realizar el script en Ruby aprovechando el hecho de que Calabash está también desarrollado en este lenguaje. Tratando de ejecutar pruebas BDT con Calabash en el APK baseline me daba cuenta de que no estaba funcionando el proceso aprendido durante los talleres. Consultando con un compañero (José Silva Ariza) me explicó que para que Calabash funcionara el APK debía tener permiso a Internet. 

Teniendo esta restricción entonces añadí la función que en el script se ve con nombre `modify_apk_for_calabash`. Esta función utiliza la librería apktool para descomprimir el apk, reemplaza en los archivos descomprimidos el `AndroidManifest.xml` original con una copia que añade el permiso a internet agregando el tag `<uses-permission android:name="android.permission.INTERNET"/>` y luego vuelve a generar el APK correspondiente, haciendo también uso de la librería de apktool.

El proceso del script de ejecución de Calabash para la aplicación baseline se modificó un poco para automatizar la ejecución de las pruebas sobre los distintos mutantes. La modificación consistió básicamente en realizar el siguiente proceso de forma iterativa:
1. Por cada mutante existente:
    1. Realizar mi proceso de instalación (copiar en el directorio del proyecto el APK del mutante).
    2. Modificar el APK para que funcione correctamente con Calabash.
    3. Ejecutar las pruebas BDT ya definidas para el baseline.
    4. Guardar el resultado de la ejecución.

El script desarrollado que realiza dicho proceso es el siguiente:

```
require 'open3'

MUTANTS_FOLDER = '/Users/cfagudelo/Documents/Projects/parcial2'.freeze
ADB_FOLDER = '/Users/cfagudelo/Library/Android/sdk/platform-tools'.freeze

APP_PACKAGE_NAME = 'com.evancharlton.mileage'.freeze
APP_DECODED_FOLDER = "./#{APP_PACKAGE_NAME}_3110".freeze
APK_NAME = "#{APP_PACKAGE_NAME}_3110.apk".freeze

def get_mutant_folder(index)
  "#{MUTANTS_FOLDER}/#{APP_PACKAGE_NAME}-mutant#{index}"
end

def uninstall_app
  File.delete("./#{APK_NAME}")
end

def install_mutant_apk(mutant_folder)
  FileUtils.cp("#{mutant_folder}/#{APK_NAME}", './')
  modify_apk_for_calabash
  system("calabash-android resign #{APK_NAME}")
end

def modify_apk_for_calabash
  system("java -jar apktool_2.3.4.jar d #{APK_NAME}")
  FileUtils.cp_r(
    './ModifiedAndroidManifest.xml',
    "#{APP_DECODED_FOLDER}/AndroidManifest.xml",
    remove_destination: true
  )
  File.delete("./#{APK_NAME}")
  system("java -jar apktool_2.3.4.jar b #{APP_DECODED_FOLDER}")
  FileUtils.cp("#{APP_DECODED_FOLDER}/dist/#{APK_NAME}", './')
  FileUtils.remove_dir(APP_DECODED_FOLDER, force: true)
end

def execute_calabash_tests(mutant)
  stdout, stderr, status = Open3.capture3("calabash-android run #{APK_NAME}")
  return if status.success?

  File.open("./bdt-reports/mutant#{mutant}-#{Time.now.to_i}.txt", 'w') do |file|
    file.write(stdout)
    file.write(stderr)
  end
end

(0..5000).each do |i|
  mutant_folder = get_mutant_folder(i)
  next unless File.directory?(mutant_folder)

  install_mutant_apk(mutant_folder)
  execute_calabash_tests(i)
  uninstall_app
end
```

### Implementación VRT
Mientras realizaba las pruebas de BDT busqué un step que me permitiera tomar un screenshot de lo que estaba ocurriendo en la ejecución y lo encontré en el step `Then /^I take a screenshot$/` pero sentí la necesidad de renombrar el screenshot tomado por Calabash. Para tal fin decidí ingresar al código fuente de Calabash para crear mi propio step definition y cree el siguiente step en el archivo `screenshot_steps.rb`:

```
Then /^I take a screenshot with filename "([^\"]*)"$/ do |filename|
  screenshot_embed(name: filename)
end
```
Con este nuevo step podía modificar mis steps definition para tomar screenshots y ponerle un nombre que me permitiera identificarlas, de esta forma simplemente modificaba mis pruebas BDT para hacer uso después de cada paso de mi nuevo step. Por ejemplo:
```
  Scenario: I can register a valid fillup
    When I enter "5" into input field number 1
    And I take a screenshot with filename "screenshot_fillup1"
    And I enter "5" into input field number 2
    And I take a screenshot with filename "screenshot_fillup2"
    And I enter "5" into input field number 3
    And I take a screenshot with filename "screenshot_fillup3"
    And I press the "Save Fillup" button
    And I take a screenshot with filename "screenshot_fillup4"
    Then I should see "5,00 g"
```
De este modo, al ejecutar mi script de pruebas sobre el baseline obtendría los screenshots de la versión baseline, mientras que al ejecutarlos sobre cada uno de los mutantes obtendría los screenshots de su ejecución.

Luego, antes de pasar a la ejecución del siguiente mutante, simplemente copio los screenshots resultantes de su ejecución a una carpeta que corresponda únicamente a sus screenshots para poder identificar a qué mutante corresponde cada uno de los screenshots generados.

Para realizar este proceso de copiado de datos en el script de ejecución del baseline:
1. Se modificó la función de instalación para que generara una carpeta en la cual guardar los screenshots del baseline añadiendo la siguiente linea: `FileUtils.mkdir(SCREENSHOTS_FOLDER)` donde `SCREENSHOTS_FOLDER = './screenshots/baseline'.freeze`
2. Se modificó la función de desinstalación para que moviera todos los screenshots generados durante la ejecución de Calabash a la carpeta correspondiente con la siguiente linea: `FileUtils.mv(Dir['./*.png'], SCREENSHOTS_FOLDER)`.

En cuanto al script de ejecución de pruebas BDD en los mutantes, se modificó de la siguiente forma para guardar los screenshots tomados durante la ejecución de las pruebas:
1. Se añadió la siguiente función:
```
def get_screenshots_folder(index)
  "./screenshots/mutant#{index}"
end
```
2. La función de instalación se modificó y quedó de la siguiente forma:
```
def install_mutant_apk(mutant)
  FileUtils.cp("#{get_mutant_folder(mutant)}/#{APK_NAME}", './')
  FileUtils.mkdir(get_screenshots_folder(mutant))
  modify_apk_for_calabash
  system("calabash-android resign #{APK_NAME}")
end
```
3. La función de desinstalación se modificó y quedó de la siguiente forma:
```
def uninstall_app(mutant)
  File.delete("./#{APK_NAME}")
  FileUtils.mv(Dir['./*.png'], get_screenshots_folder(mutant))
end
```

Teniendo ya los screenshots del baseline junto con los screenshots de cada uno de los mutantes, se realizó el siguiente script en un proyecto Nodejs distinto para ejecutar las comparaciones y guardar la imagen de comparación visual si la diferencia superaba un threshold del 10%:

```
const resemble = require('resemblejs');
const fs = require('fs');
const find = require('find');

const differenceThreshold = 0.1;

function getMutantScreenshotsFolder(mutant) {
  return `../bdt/screenshots/mutant${mutant}`;
}

function getDiff(mutant) {
  find.file(getMutantScreenshotsFolder(mutant), mutantScreenshots => {
    mutantScreenshots.forEach(mutantScreenshot => {
      const filenameSplit = mutantScreenshot.split('/');
      const filename = filenameSplit[filenameSplit.length - 1];
      const baselineScreenshot = `../bdt/screenshots/baseline/${filename}`;

      resemble(mutantScreenshot)
        .compareTo(baselineScreenshot)
        .ignoreLess()
        .onComplete(function (data) {
          const misMatchPercentage = data.misMatchPercentage;
          if (parseFloat(misMatchPercentage) > differenceThreshold) {
            const filenameWithoutExtension = filename.split('.')[0];
            fs.writeFileSync(
              `${getMutantScreenshotsFolder(mutant)}/${filenameWithoutExtension}-comparison.png`,
              data.getBuffer()
            );
          }
        });
    });
  });
}

function execute() {
  for (let mutant = 0; mutant < 5000; mutant++) {
    if (fs.existsSync(getMutantScreenshotsFolder(mutant))) {
      getDiff(mutant);
    }
  }
}

execute();
```
## Resultados
Se ejecutaron las pruebas aleatorias durante un periodo de apróximadamente 18 horas. Durante este periodo se encontraron 526 errores en los mutantes. Los reportes individuales que indican el mutante que falló, la semilla que generó el error de ejecución y el log de error de la ejecución pueden encontrarse en el archivo reports.zip de la carpeta random.

Las pruebas BDD y el VRT sobre los screenshots de los mutantes que habían sido ejecutados se llevaron a cabo durante un periodo de aproximadamente 5 horas. Durante este periodo de tiempo se pudieron ejecutar las pruebas BDD hasta el mutante 412. Durante este tiempo 34 mutantes reportaron errores, estos reportes que incluyen la descripción del fallo de la prueba según Calabash, pueden encontrarse en el archivo bdt-reports.zip. También durante este periodo de tiempo, pocos mutantes reportaron errores de VRT con las pruebas realizadas. Los screenshots que reportaron una diferencia mayor al 10% con VRT pueden encontrarse en la carpeta bdt/vrt-errors.