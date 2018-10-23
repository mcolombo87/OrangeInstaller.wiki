# OrangeInstaller
**Manual de usuario**
v2.x.x
Beta

## Introducción.

OrangeInstaller es un instalador para la suite empresarial OpenOrange (http://openorange.com/). Dado que OpenOrange posee variadas configuraciones dependiendo de los módulos activos y otras configuraciones, OrangeInstaller ofrece un entorno sencillo y configurable para facilitar la instalación de la aplicación.

## Sistemas Operativos Soportados:

Se verificó la ejecución de OrangeInstaller en los siguientes sistemas.

**Windows 7, 8.1  y 10 (32 & 64 bits).**

**Ubuntu 16.**

**Linux Mint.**

**Ubuntu 14 (Sólo con modo Consola).**

**OpenSuse**


## Pre-Requisito de ejecución:

Para Windows no se requiere más que la descarga de la aplicación, sin embargo en linux se requiere previamente la instalación de SVN para su correcto funcionamiento.

Puede instalar SVN con el siguiente comando en la terminal (requerirá credenciales)
`~$ Sudo apt-get install subversion`


## Instalación.

Para comenzar a usar la aplicación debe dirigirse a la página de descarga https://github.com/mcolombo87/OrangeInstaller/releases una vez ahí usar el enlace a drive y descargar la versión para el sistema operativo que utiliza. OrangeInstaller no requiere instalación previa, basta con descomprimir la aplicación y ejecutarla* **.

*Nota: En linux debe ejecutarse mediante consola, sobre la carpeta descomprimida mediante “./OrangeInstaller”. En distribuciones de Ubuntu puede ejecutarse con doble click sobre “OrangeInstaller”, si no funciona, corroborar que tenga permisos de ejecución.

** Nota IMPORTANTE: La primera ejecución del programa en un equipo nuevo, es decir, en el que nunca se ejecutó, puede demorar el arranque unos minutos. 

## Guía de Uso:

### Modos de uso.

Actualmente cuenta con 2 modos de uso principales, Consola (prompt interface) ó Ventana (GUI). A continuación se describen ambas formas de uso.
	
### Ejecutables.

Existen 3 archivos ejecutables para utilizar en distintas plataformas.
Para Windows 8/10 (Con Netframework 4.1): OI_Installer.exe (este ejecutable acepta parametros --console y --debug).
Para Windows 7 (o otros Windows con Netframework < 4.1): OrangeInstaller.exe (Este ejecutable no acepta parámetros). 
OI.exe es un ejecutable que opera en todas las plataformas de Windows y su función principal es la de proveer soporte para el uso de consola. Ejecutarlo solo mediante el comando “--console”.

## Modo GUI

### GUI: Primera pantalla: Selección de empresa.

Al iniciar, la aplicación primero validará la conexión a la base de datos, en caso de fallar se informará una leyenda en pantalla. 
En la primera interacción, se le solicitará un código de compañía. Este código de 8 dígitos alfanumérico es único para cada empresa y tienen una vigencia determinada. En caso de que el código sea válido aparecerá el nombre de la empresa a la que corresponde. Si el código es inválido o se encuentra vencido no podrá continuar (en este caso solicite un nuevo código al centro de atención al cliente de OpenOrange mediante un CASO o bien por correo electrónico).
 
![Pantalla Inicial](https://lh6.googleusercontent.com/yh6-0Oz9TO2yzBUPD5327SQck32LKjC1TCjdY72p9R7bzysw5IqaklVuL_8auFBQR5CIppvdNAT4rT5ousc_XeP1owzY0t82uyCVbHBYoxOVM1oFi7tUHYUfFhuvItIK6z9pFiWr)
_Pantalla inicial_

Una vez ingresado un código válido, presione el botón “Listo” para continuar* y OpenOrange será automáticamente instalado en el path por defecto**

*Nota: El botón “Listo” (Ready) sólo se activará si el código ingresado es válido.

**Nota: El path por defecto es definido en el archivo de configuración inicial, ver sección “Archivo de Configuración y log de instalación.” para más información.

![Descripción Pantalla Inicial](https://lh4.googleusercontent.com/cbS0W1bsM5i_co1O19HHTpcjS9H1FV5PE5vktz54xknE9nHi_yCEPOiqzTuqvxRCTNwi5gVz26O7FA)
1. Área de Notificaciones: Información que se envía a cada usuario al iniciar la aplicación. Las notificaciones iniciales corresponden a todos los usuarios, al ingresar un código válido pueden ingresar notificaciones personalizadas a cada cliente.
2. Cuadro de ingreso de código de compañía.
3. Activar “Opciones Avanzadas”, se debe mantener activo al clickear en “Listo”

Algunas opciones adicionales se encuentran disponibles tildando “Opciones Avanzadas”, estas permiten modificar levemente la instalación. Si el tilde de las opciones avanzadas se encuentra activo al momento de presionar “Listo”, en lugar de iniciar la instalación, se abrirá una nueva ventana.

![Opciones Avanzadas](https://lh4.googleusercontent.com/_1eyEtPcwBpkqzN4R1UFfEwDnzVH0ZknAWUCwBDkRLouqE-sxMIno4LRAvWc5nVw74i0-7M9_M89SmWSuP23GGfzGMDH8QpZNarFz7ZEB5YJI0BtuutIm_HBgSDKdvz8P1DAXDic)

_Seleccionar Directorio: _Esta opción permite modificar el lugar donde se instalará OpenOrange, reemplazando la ruta por defecto mediante un cuadro de selección de directorio (Ver “Segunda pantalla…”).
Insertar Credenciales de SVN manualmente: Permite ingresar nuevo usuario y password de SVN, cambiando las que por defecto utiliza la empresa (No se recomienda activar está opción, al menos que exista algún problema con las credenciales de la empresa).
_Mostrar reporte al finalizar_: Muestra el informe final de instalación inmediatamente al terminar de instalar, de otro modo se puede ver presionando el botón de “ver Reporte”. (No disponible en la versión Beta 2.1.3).
Crear Acceso Directo: Genera un acceso directo de la instalación (sólo disponible para Windows, no tiene efecto alguno en otros SO).
_Abrir con Consola_: Modifica el acceso directo creado para iniciar OpenOrange con la consola de fondo).
Ultima carpeta con Nombre de Empresa: Por defecto, la instalación agrega al path incluido en la configuración inicial el nombre de la empresa que se instala. Si desactiva está opción se omite esta carpeta (Esta opción asegura que la instalación siempre estará contenida en un directorio).

### GUI: Segunda pantalla: Ruta de Instalación y credenciales SVN.

La segunda pantalla de instalación (solo activa si se activan las opciones avanzadas) informa el directorio de instalación, la empresa seleccionada a instalar, permite el ingreso de un nuevo directorio de instalación y el ingreso de las credenciales de SVN. La selección del directorio no es obligatoria, si no se hace se toma el directorio por defecto* El ingreso de usuario y contraseña de SVN, se hace por única vez y no se volverá a solicitar nuevamente**. Cuando los campos de SVN se completen, se habilitará el botón de instalación.
Los componentes de configuración se encontrarán habilitados sólo si fueron seleccionados en las opciones avanzadas.

![Segunda Pantalla (Si se activa)](https://lh6.googleusercontent.com/TMIt0d8xTVrS7578UDGxl0qnIvRLDddLzuy_Huh1AUUqznzxOU84ifUQyqGb3p9xU5QbBDy4hHBKYr2ttFu5h6vOKVfqhpK2b4RqDRY6v4y_WMZw0w3zAtT-ur2Wr2cYZDMR-KmF)
_Selector de Directorio (Carpeta de instalación)_
_Ingreso de credenciales de SVN_
_Información sobre Empresa a Instalar y Directorio de instalación_

> *Nota: El directorio por defecto se define en el archivo de ‘conf’ en la carpeta del sistema.
	
> **Nota: Se validan que las credenciales ingresadas sean válidas, si existe un error en usuario y/o contraseña, el sistema lo informará y la instalación no será llevada a cabo. Lea el LOG del software si la instalación no se está realizando correctamente.

### GUI: Tercera pantalla: Instalación en progreso.

Aceptada la instalación, el software comenzará la instalación de OpenOrange informando cada módulo en descarga. Un indicador de actividad le hará saber que el progreso de instalación se está llevando a cabo, junto con distintos mensajes informativos. Una vez finalizada la instalación, será informado, el indicador de progreso desaparecerá y la opción de finalizar quedará activa. La instalación puede ser cancelada si la ventana es cerrada.

![Instalación en Progreso](https://lh3.googleusercontent.com/7LKfL1w09tS4nhYfgdW_Iqj56InquhpdxHmOMG8sZgpl27xJDWYvepOiwKwndawt5hzZqKQs0ORPcSsn7lGVX9GUioZcq9QN2KbqUcYbMg0k4EzlnX0KqgYonoHaiVyWH2muxZrC)
_Barra de información._
_Indicador de Actividad._


### GUI: Reporte Final.

Al final de la instalación se podrá ver un reporte con un resumen de la instalación. Para acceder al mismo basta con presionar el botón “Ver Reporte” (“Show Report”) cuando la instalación finaliza. Aparecerá entonces el reporte de la instalación, el cual cuenta con 3 opciones.

![Reporte Final](https://lh3.googleusercontent.com/a5bBitH2LwB4_HA8MObMXjHe1DSQ2XW1Ztog-bdNwZqVTP5NoeU8lGS11urQvnp08vjB_HYcR8LXr1ezRGdvZu9B5M9gVlcVUKxBmBOAkHzdzDqQ2ifUg0h_ioYABIqkQ8emLISj)

_Copiar al portapapeles!:_ Este botón copia todo el contenido del reporte para que luega se pueda “pegar” donde se desee. Esto es lo mismo que seleccionar todo el contenido y “copiar” utilizando el menú del botón derecho o el atajo de teclas.
Guardar Reporte: Permite almacenar el reporte como un archivo de texto. Al seleccionar esta opción se iniciará una ventana de diálogo donde deberá seleccionar el directorio de destino. Si bien se define automáticamente un nombre para el reporte (en el cual se estampa el nombre de la empresa instalada, la fecha y hora), puede modificar el mismo renombrandolo a criterio.
_Salir: _Cierra la aplicación dando por finalizada la instalación.

_Modo Prompt (consola)_

### Uso mediante consola: Prompt interface.

El software cuenta con una interfaz rápida de uso mediante consola. Para iniciar la misma se debe enviar el parámetro “--console” o “-c” al ejecutable.
En WINDOWS, el ejecutable “OI.exe”* está preparado para iniciar la consola al recibir el parámetro, si se ejecuta normalmente abrirá la interfaz gráfica con una consola en modo “debug”. Tambien se puede utilizar el ejecutable “OI_OrangeInstaller.exe”.

> *Nota: El ejecutable “OrangeInstaller.exe” admite el parámetro pero no inicializa la consola por restricciones en el mismo. No intente usarlo de esta manera.

Al iniciar el sistema le solicitará en primera instancia el código de la empresa. 

![Modo consola](https://lh3.googleusercontent.com/pamV0rha-FEnvTr1ltMFc_ZQiTApxhnZZ697jUMhPTBfYPz5MPl9ZK7-u-rgWDU29oWbl-H3KJ4sS_dPtWaMhT2Mh5Vu3Bt99NXYtV4Y4OFoLzzm1DfBxRkBIQvQGFmKQ3aEjAIx)

Una vez seleccionada la empresa el sistema buscará confirmar la instalación. En este momento puede presionar “Enter” para continuar, “exit” para cancelar o bien ingresar “0” para elegir un directorio de instalación.

![Modo Consola](https://lh3.googleusercontent.com/ftp-T3UEC6WaP4Pnawl0wxUAuQEAqLMTcfWZPitvSvAqkhXpKdVqHFKcVJd-kGNhE4G__MvoI6g-8t5xkNymgkCOTjy3k1wCXr7PNuZMSuoXtEvpy6oDUNujkHDOQMxBXELRIcY4)

Si no se elige un directorio de instalación, OpenOrange será instalado en el path por defecto, en caso de querer ingresar uno debe asegurarse que la ruta indicada sea correcta o el programa no va funcionar correctamente. En caso de requerir ayuda puede ingresar “help” y el sistema le mostrará un ejemplo de path para ingresar depende del SO que tenga.
	
![Modo consola](https://lh5.googleusercontent.com/8G0jpilBvCgCoqmnqVVCb2GghxNkAgFMxGq8s8KdFnJAw5rJLxHaTDH8ZlbLmD-spvBpWl8q2WIUf9tu6Y2FWA57TUMsE9mSsmW8xPhwi6nQ1UFENFSjw5S7VWRpL2VLccwQv7hf)
Al confirmar, se comenzará a instalar OpenOrange Software.

## Archivo de Configuración y log de instalación.

El sistema cuenta con un archivo de configuración (conf.cfg), el cual puede ser editado con cualquier editor de texto. En el mismo se almacena la configuración de acceso a la base de datos del instalador y la ruta de instalación por defecto**. A continuación se describen los parámetros de configuración (si no está seguro no se recomienda ningún cambio al archivo, puesto que podría provocar errores en la ejecución).

`[database]`

`dbEnigne=mysql	Motor de SQL (DBMS en el que corre la base de datos del instalador)`

`basename=BXCX4N2C4m2A0	Nombre de la BD de la aplicación`

`host=XC2ZKgB0.B00B.K0	Dirección de acceso a la BD de la aplicación`

`port=UUbO	Puerto de acceso a la BD de la aplicación`

`username=X40ZF2gZBN0KK24	Usuario de acceso a la BD`

`password=aC2Za40ZF2TYU6	Contraseña de Acceso a la BD`

`[System]`

`Language=es		Lenguaje del instalador. Los idiomas disponibles son ‘es’ (Español)  y ‘en’ (Ingles)`

`DefaultPath=C:\OpenOrange	Ruta de instalación por defecto.*`

`Version=2.X             Versión del software.`


> *Nota: En WINDOWS, la ruta de instalación siempre debe ser absoluta (junto con la unidad) y la carpeta donde se instalará. En LINUX, se definen las carpetas por debajo de la carpeta del usuario (/home/user/MICARPETADEINSTALACION).

La aplicación cuenta con un archivo LOG (install.log) el cual registra pasos de la instalación, El envió de parámetros a SVN y la salida del mismo, además de los errores de este se trasmiten a los archivos “svnOut.log” y “svnErr.log”. Se puede abrir con cualquier editor de texto.

> **Nota de Versión: Los datos de accesos a la base se encuentran CIFRADOS, no los modifique. Comunicarse con el Centro de Atención al Cliente de OpenOrange si no logra acceso a la Base de Datos.

## Auto-Update (A partir de la versión 2.5)

A partir de la versión 2.5, OI cuenta con una pequeña aplicación para actualizarse. Al ejecutar el archivo “OIUpdate”, el sistema verificará si hay actualizaciones pendientes, de existir las aplicará automáticamente. En caso de que no existan actualizaciones pendientes, se informará y no hará ninguna acción.

![Auto-Update si existen actualizaciones](https://lh5.googleusercontent.com/TeT-r3gzS8HHnilzXctfspwwHI0BaHf2zfTnWIY5BGjMCmDj21zG5sTFlEabdc3NWCqWHk5EwCj8ZFSZvzt-NU4JWq8r3H8e0mcPB4YNa04lJjw5Ksqc06Lzs4lOzsC6lay7lFMu)

> ***Las actualizaciones se informan en el área de notificación al iniciar la aplicación, se recomienda ejecutar el auto-update en caso de que una nueva versión esté disponible***

![Auto-Update sin pendientes.](https://lh3.googleusercontent.com/Cr3j16pRmr6CbSNk4s3BRDkJyB4yHhCuawFrUQkQIAGq_ves2sLXChSFruNF0Lha8oUlM-BimEd6ueHxhaqe3cKoUQoMBiEhhdhu8k6qsHfNFIM40JVusiySmOMetbQ5D6IEjtr5)


***

CUALQUIER ERROR INFORME: mcolombo@openorange.com o bien en [https://github.com/mcolombo87/OrangeInstaller/issues](https://github.com/mcolombo87/OrangeInstaller/issues). Gracias por su colaboración!
