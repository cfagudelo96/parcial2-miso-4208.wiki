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

## Resultados
