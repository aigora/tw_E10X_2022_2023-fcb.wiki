1. **FUNCIONAMIENTO**

En primer lugar, te aparece información sobre la empresa de la cual hemos obtenido los datos, para ello hemos utilizado un fichero denominado descripcion.red.electrica.txt.
Además hemos configurado un menú en el que se te abren diversas opciones:

![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Interfaz.png)
- **Opción 1:**
 Breve explicación sobre como utilizar de forma correcta la aplicación.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/instrucciones.1.png)
     

- **Opción 2:** Se ejecuta la función de leer el fichero denominado generacion_por_tecnologias_21_22_puntos_simplificado.csv y almacena los datos en un vector de estructuras. Además se abre un submenú en el que se te abren diversas opciones de consulta de información:
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/submenubasedatos.png)


 * Mostrar datos: En este apartado te da a su vez la opción de ver información del año 2021 o del año 2022. Dependiendo del año elegido te aparece la 
   información de los megavatios obtenidos en cada mes de cada tipo.

 Da la opción para ver los datos de 2021 o 2021. 
 ![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Eleccion%20de%20datos%20por%20a%C3%B1o.png)

  Si se leen los datos de 2021:
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/a%C3%B1ounaenergia2021.png)


Si se leen los datos de 2022:
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/a%C3%B1ounaenergia2022.png)
   

 * Datos estadísticos: En esta parte te permite elegir el tipo de generación de energía de la que quieras ver datos estadísticos. Estos datos son valor 
   mínimo y máximo, media y generación total de cada año y también te permite ver la diferencia de energía generada entre 2021 y 2022. Esta información 
   viene implementada en funciones.
     primero sale un submenu para seleccionar de que tipo de energía quieres ver los datos.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Eleccion%20para%20ver%20datos%20estad%C3%ADsticos.png)
   Después te salen los datos
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Datos%20estad%C3%ADsticos%20de%20una%20energ%C3%ADa.png)

 * Mercados : Cuando seleccionas esta opción se abre un submenu en el que seleccionas lo que quieres hacer en esta opción.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Mercados.png)
   En este submenu si accedes a precio de la luz puedes consultar los precios industriales y comerciales.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Precio%20luz%20nivel%20comercial.png)![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Precio%20luz%20nivel%20industrial.png)

En la opción comercio se abre un submenú en el que puedes navegar para consultar distintos datos.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/submenucomercio.png)

Si seleccionas la opción mostrar datos se mostrán las interacciones con otros países cercanos a la península.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/mostrardatoscomercio.png)

si seleccionas la opción de datos estadísticos podrás ver las medias de los datos mostrados anteriormente.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/mostrardatoscomercio.png)

 
- **Opción 3:** 
Se ejecuta un submenú en el que puedes seleccionar varias opciones.
si seleccionas la opción de datos estadísticos aparecerá un submenú para elegir que hacer
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Interfaz%20registro.png)

 si seleccionas la opción de registrarte, te preguntará por tu nombre, apellidos y edad y lo almacenará en el fichero registros.txt
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/registronombre.png)

si seleccionas la opción ver registros verás todos los registros que ha habido últimamnete.
![](https://github.com/aigora/tw_E10X_2022_2023-fcb/blob/master/IMAGES/Ver%20personas%20registradas.png)

si seleccionas la opción eliminar registro se eliminarán los datos del fichero txt.

- **Opción 4:** 
Si se elige esta opción se termina el programa
