Bienvenido a tw_E10X_2022_2023-fcb wiki!
1. **FUNCIONAMIENTO:**
En primer lugar, te aparece información sobre la empresa de la cual hemos obtenido los datos, para ello hemos utilizado un fichero denominado descripcion.red.electrica.txt.
Además hemos configurado un menú en el que se te abren diversas opciones:
- Opción 1: Breve explicación sobre como utilizar de forma correcta la aplicación.
- Opcion 2: Se ejecuta la función de leer el fichero denominado generacion_por_tecnologias_21_22_puntos_simplificado.csv y almacena los datos en un vector de estructuras. Además se abre un submenú en el que se te abren diversas opciones de consulta de información:
 * Mostrar datos: En este apartado te da a su vez la opción de ver información del año 2021 o del año 2022. Dependiendo del año elegido te aparece la 
   información de los megavatios obtenidos en cada mes de cada tipo.
 * Datos estadísticos: En esta parte te permite elegir el tipo de generación de energía de la que quieras ver datos estadísticos. Estos datos son valor 
   mínimo y máximo, media y generación total de cada año y también te permite ver la diferencia de energía generada entre 2021 y 2022. Esta información 
   viene implementada en funciones.
 * Mercados : Aquí se pueden consultar diferentes datos como el precio de la luz. También se tiene la opción de "comercio" en la que si el usuario decide entrar, verá que puede acceder a los datos de exportaciones e importaciones leyendo el fichero todas-fronteras-fisicos_01-2021_12-2022.csv
también puede acceder a distintos datos estadísticos.
 * Salir de base de datos: Tienes la opción de salirte de la base de datos.
- Opción 3: Se ejecuta la opción de abrir un fichero denominado registro.txt y escribir en él. Este registro de la persona se queda guardado en dicho 
  fichero. Es decir esta información no se pierde.

**FUNCIONES**
En este apartado se va a explicar la utilidad y funcionamiento de cada una de las funciones implementadas en el código junto con sus prototipos reales. 
 * void mostrar_introduccion(void). Esta función
 * void programaEnUnaFuncion(Energias registros[FILAS]);
 * void lectura_fichero_expor(exportacion paises[FILAS2]). Esta función es la encargada de abrir el fichero "todas-fronteras-fisicos_01-2021_12-2022.csv". funciona con un bucle for que coge las 5 primeras filas del archivo (para no enseñarlas por pantalla)****. Después con otro bucle while, se separan los elementos por comas y se guarda el título de la generación. Por último se almacenan los datos en un vector de estructuras con un bucle while
 * void base_de_datos(Energias registros[FILAS],exportacion paises[FILAS2]). Con esta función se muestra la base de datos, sus diferentes entradas y en cada entrada, hay distintas sub-entradas. El grueso de la función depende de un switch-case en el que se prevén 4 opciones: con la primera opción podemos ver los datos de generación, escogiendo el año del que queremos la información, también con un switch-case anidado.
En la segunda opción se presentan todos los datos estadísticos para cada energía. Con la tercera opcion del switch-case se puede acceder a datos de la opción "mercados" y por último como cuarta opción el usuario tiene la opción de salir de la base de datos.
 * void datos_estadisticos(Energias registros[FILAS]). Esta función es la que muestra los datos estadísticos al usuario, primero pregunta sobre que energía quiere información y nuevamente, mediante un switch-case, dependiendo de lo que escriba el usuario se le darán los datos estadísticos de la generación que desee.
 * void mercados(Energias registros[FILAS],exportacion paises[FILAS2]);
 * double minimo2021(Energias tipo);
 * double minimo2022(Energias tipo);
 * double emax2021(Energias tipo);
 * double emax2022(Energias tipo);
 * double mediaprimerano(Energias tipo);
 * double mediasegundoano(Energias tipo);
 * double sumaenergia2021(Energias tipo);
 * double sumaenergia2022(Energias tipo);
 * double diferencia_2021_2022(Energias tipo);
 * void registro();
 * void mesmaximo2021(Energias tipo);
 * void mesmaximo2022(Energias tipo);
 * void exportaciones(exportacion paises[FILAS2]);


