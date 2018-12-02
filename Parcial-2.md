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
* Pruebas automatizadas con herramientas de Record and Replay.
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

## Resultados
