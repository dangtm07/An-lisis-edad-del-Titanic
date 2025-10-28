2025![](Aspose.Words.9cd751be-f699-4e53-9ec3-00aed372b9d4.001.png)

Análisis de la edad de los pasajeros del Titanic

UNIVERSIDAD DEALCALÁ

DANIEL GÓMEZ-TOLEDANO MARTÍNEZ

Análisis de la edad de los pasajeros del Titanic 

Índice 

Contenido 

[Introducción ................................................................................................................................. 2 ](#_page2_x82.00_y70.92)[Contexto ................................................................................................................................... 2 ](#_page2_x82.00_y108.92)[Objetivo .................................................................................................................................... 2 ](#_page2_x82.00_y179.92)[Alcance..................................................................................................................................... 2 ](#_page2_x82.00_y248.92)[Metodología ................................................................................................................................. 3 ](#_page3_x82.00_y70.92)[Origen de los datos ................................................................................................................ 3 ](#_page3_x82.00_y90.92)[Herramientas ........................................................................................................................... 3 ](#_page3_x82.00_y161.92)[Diseño ...................................................................................................................................... 3 ](#_page3_x82.00_y226.92)[Resultados ................................................................................................................................... 4 ](#_page4_x82.00_y70.92)[Medidas estadísticas ............................................................................................................. 4 ](#_page4_x82.00_y90.92)[Tablas de contingencia .......................................................................................................... 5 ](#_page5_x82.00_y70.92)[Diagramas ............................................................................................................................... 5 ](#_page5_x82.00_y547.92)[Análisis de resultados ................................................................................................................ 7 ](#_page7_x82.00_y70.92)[Conclusiones ............................................................................................................................... 8 ](#_page8_x82.00_y92.92)

<a name="_page2_x82.00_y70.92"></a>Introducción 

<a name="_page2_x82.00_y108.92"></a>Contexto 

El Titanic fue un trasatlántico británico que llevó alrededor de 1500 pasajeros, hombres y mujeres de todos los rangos de edad, Niños, jóvenes, adultos y ancianos

<a name="_page2_x82.00_y179.92"></a>Objetivo 

El objetivo de la investigación llevada a cabo ha sido realizar un análisis estadístico descriptivo de la demografía del barco, comprobando si hay diferencias entre hombres, mujeres y sus respectivas edades. 

<a name="_page2_x82.00_y248.92"></a>Alcance 

La investigación se limita a los pasajeros del barco, y se utilizado una muestra de 200 personas de 696 

<a name="_page3_x82.00_y70.92"></a>Metodología 

<a name="_page3_x82.00_y90.92"></a>Origen de los datos 

Se ha trabajado con un archivo “Titanic-Dataset.csv” que incluye las edades de la muestra, así como el sexo de cada miembro de la muestra, siendo B el grupo de la edad y A el grupo del sexo. Se ha obtenido de[` `*kaggle.com* ](https://www.kaggle.com/datasets/yasserh/titanic-dataset)

<a name="_page3_x82.00_y161.92"></a>Herramientas 

Se han procesado los datos utilizando la aplicación RStudio para Windows, versión 2025.09.0+387 y los paquetes de funciones: “modeest” para calcular la moda, y “e1071” para calcular los coeficientes de asimetría y apunamiento. 

<a name="_page3_x82.00_y226.92"></a>Diseño 

El resumen del diseño es el siguiente: 

- Variables estadísticas; 
  - Se ha analizado la variable estadística “edad” que representa la edad del pasajero, de tipo cuantitativo discreto, con valores positivos que pueden ser mayores o iguales a 1 
- Población: 696 pasajeros 
  - Cada individuo de la población representa un pasajero del barco. 
- Muestra: 200 pasajeros, de los cuales 125 son hombres y 75 son mujeres. 
- Organización de datos: Se han eliminado del archivo “Titanic-Dataset” los datos erróneos (edades superiores a 100 años y espacios vacíos) resultando un total de 696 observaciones válidas. Se ha modificado el archivo eliminando el resto de columnas que no fuesen Sexo y Edad 

<a name="_page4_x82.00_y70.92"></a>Resultados 

<a name="_page4_x82.00_y90.92"></a>Medidas estadísticas 

En la tabla 1 se muestran los resultados de las medidas estadísticas de centralización, dispersión, localización y forma más relevantes, para el total de pasajeros de la muestra, y para los pasajeros hombres y mujeres. 

**Tabla 1. Medidas estadísticas descriptivas** 



|**Medida** |**Todos** |**Mujeres** |**Hombres** |
| - | - | - | - |
|Tamaño de muestra |200 |75 |125 |
|**Medidas de Centralización** ||||
|Media |29\.52 |28\.96 |29\.85 |
|Mediana |28 |29 |28 |
|**Medidas de dispersión** ||||
|Mínimo |1 |1 |1 |
|Máximo |92 |63 |92 |
|Rango |91 |62 |91 |
|Varianza |211\.67 |205\.09 |217 |
|Desviación estándar |14\.55 |14\.32 |14\.73 |
|Coeficiente de variación |0\.49 |0\.49 |0\.49 |
|**Medidas de localización** ||||
|Primer cuartil (Q1) |20\.75 |22 |20 |
|Tercer cuartil (Q3) |38 |39 |38 |
|Rango intercuartílico (IQR) |17\.25 |17 |18 |
|**Medidas de forma** ||||
|Coeficiente de asimetría |0\.53 |0\.09 |0\.77 |
|Coeficiente de apuntamiento (curtosis) |1\.13 |-0.22 |1\.73 |
|**Otras** ||||
|Valores inferiores a la media |109 |37 |69 |
|Valores superiores a la media |91 |56 |38 |

<a name="_page5_x82.00_y70.92"></a>Tablas de contingencia 

En la tabla 2 se muestra la tabla de contingencia para las variables edad y sexo en el caso de agrupar las edades en 10 grupos. En la tabla se representa con f las frecuencias absolutas y con h las frecuencias relativas. 

**Tabla 2. Tabla de contingencia para edad y sexo (con 10 intervalos)** 



|Edad/Sexo |Mujeres |Hombres |Fedad |Hedad |
| - | - | - | - | - |
|[0,10) |9 |10 |19 |0\.10 |
|[10,20) |8 |21 |29 |0\.14 |
|[20,30) |23 |38 |61 |0\.3 |
|[30,40) |16 |26 |42 |0\.21 |
|[40,50) |12 |17 |29 |0\.15 |
|[50,60) |5 |8 |13 |0\.06 |
|[60,70) |2 |4 |6 |0\.03 |
|[70,80) |0 |0 |0 |0\.00 |
|[80,90) |0 |0 |0 |0\.00 |
|[90,100) |0 |1 |1 |0\.00 |
|Fsexo |75 |125 |200 ||
|Hsexo |0\.38 |0\.62 ||1 |

En la tabla 3 se muestra la tabla de contingencia para las variables edad y sexo agrupando la edad en 4 intervalos, diferenciando el rango de edad: Niños (edad entre 0 y 12 años), jóvenes (entre 12 y 24 años), adultos (entre 24 y 65 años) y ancianos (entre 65 y 100 años). 

**Tabla 3. Tabla de contingencia para edad y sexo (con 4 intervalos)** 



|Edad/Sexo |Mujer |Hombre |Fedad |Hedad |
| - | - | - | - | - |
|[0,12) Niño |9 |10 |19 |0\.10 |
|[12,24) Joven |14 |32 |46 |0\.23 |
|[24,65) Adulto |52 |81 |133 |0\.66 |
|[65,100) Anciano |0 |2 |2 |0\.01 |
|Fsexo |75 |125 |200 ||
|Hsexo |0\.38 |0\.62 ||1 |

<a name="_page5_x82.00_y547.92"></a>Diagramas 

En la figura 1 se muestra el porcentaje de pasajeros por sexo, el número total de pasajeros es de 200. 

**Figura 1. Diagrama con el porcentaje de pasajeros por sexo**  

En la figura 2 se muestran los histogramas y diagramas de caja (boxplot) de la variable edad, en el caso de los histogramas, agrupada en seis intervalos, considerando todos los pasajeros (izquierda), sólo los hombres (centro) y las mujeres (derecha). En los diagramas aparecen tanto la mediana (línea negra continua) como la media (línea roja discontinua). 

**Figura 2. Histograma y diagramas de caja de la edad de todos los pasajeros y según el sexo** 

En la figura 3 se muestran los porcentajes de pasajeros y su rango de edad: Niños (edad entre 0 y 12 años), jóvenes (entre 12 y 24 años), adultos (entre 24 y 65 años) y ancianos (entre 65 y 100 años). ![](Aspose.Words.9cd751be-f699-4e53-9ec3-00aed372b9d4.002.jpeg)

**Figura 3. Diagramas de grupo de edades de los pasajeros** 

![](Aspose.Words.9cd751be-f699-4e53-9ec3-00aed372b9d4.003.png)

<a name="_page7_x82.00_y70.92"></a>Análisis de resultados 

Del total de 200 pasajeros, el 62% son hombres (125 pasajeros) y el 38% mujeres (75 pasajeras), como se representa en la figura 1 y se indica en la tabla 1. 

De los resultados obtenidos (tabla 1) y de la observación de los histogramas y diagramas de caja (figura 2), puede comprobarse que los hombres presentan una media ligeramente superior (media de 29.85), mientras que las mujeres tienen una mediana algo más alta (media de 29). En el caso de los hombres, la media es superior a la mediana (media de 29.85). Y en el caso de las mujeres, es ligeramente inferior (media de 28.96). En total, la media es mayor a la mediana, lo que indica que hay más pasajeros con edad inferior a la media (109 pasajeros con edad inferior a la media), lo que se confirma con el coeficiente de asimetría, que es positivo en ambos sexos, por lo que en los dos hay una asimetría hacia la derecha, como se aprecia en los histogramas de la figura 2. Así, el 55% de los hombres y el 49% de las mujeres tienen una edad inferior a la media. 

Aunque el rango de edades en los hombres es mayor (debido al hombre de 92 años de edad), la desviación estándar y el coeficiente de variación son muy similares en ambos sexos, lo que indica que la variabilidad relativa de las edades es similar. 

La mayor dispersión en el grupo de hombres también se aprecia en los diagramas de caja, ya que el rango intercuartílico de este grupo es mayor que el de las mujeres. De acuerdo con los valores del primer y tercer cuartil en la tabla, el 50% de las mujeres se sitúa entre los 22 y 39** años, lo que supone un rango intercuartílico de 17. En cambio, en los hombres, el 50% de los valores se concentra entre los 20 y 38 años, con un rango intercuartílico de 18. Esta diferencia indica que, en la zona central de la distribución, las edades están más dispersas. 

La mayor dispersión en ambos grupos se concentra en las edades altas, lo que se aprecia en los diagramas de caja mediante un bigote superior más largo que el inferior. En particular, en el grupo de los hombres se observa una mayor amplitud en los valores elevados, dado que la edad máxima registrada es de 92 años, notablemente superior al resto del conjunto. En las mujeres, aunque también existe variabilidad en edades altas, el valor máximo es de 63 años, lo que indica un ligero menor grado de dispersión en comparación con los hombres. 

El coeficiente de apuntamiento en el sexo femenino es negativo (-0,22 de coeficiente de apuntamiento) y el de los hombres es positivo (+1.73 de coeficiente de apuntamiento), lo que indica que la distribución de frecuencias de las mujeres tiene menor apuntamiento que la de los hombres, como lo confirma su histograma (figura 2); mientras que el de los hombres tiene un apuntamiento mayor (“leptocúrtica”). Lo que indica que, para el sexo femenino, las edades están más repartidas entre los diferentes intervalos considerados en el histograma y las edades de los hombres se concentran más en torno a la media. 

En relación con las edades de los niños (edades de entre 0 y 12 años), jóvenes (edades de entre 12 y 24 años), adultos (edades de entre 24 y 65 años) y ancianos (edades superiores o iguales a 65 años), considerando la muestra completa o por sexos, como se muestra en la figura 3, la mayoría de los pasajeros tienen una edad adulta (66%) en el caso de todos los pasajeros, un 65% en sexo masculino y un 69% en el sexo femenino. Destaca que en las mujeres no hay pasajeros con edad de anciano (0%), y hay menos jóvenes (19%), pero más adultos (69%) y niños (12%) en comparación a los porcentajes de los hombres. 

<a name="_page8_x82.00_y92.92"></a>Conclusiones 

A partir del análisis de los resultados obtenidos, puede concluirse que las edades de los pasajeros del barco en general son elevadas, destacando los hombres, con una media superior a las mujeres y un mayor porcentaje de pasajeros jovenes y adultos. Los datos tienen una dispersión considerable (debido a algunos casos de pasajeros muy jóvenes 1 o 2 años y otros muy mayores, hasta 92 años) y una tendencia a edades inferiores a la media, junto a algunos datos extraordinarios, destacando un pasajero hombre con una edad muy superior al resto (92 años) 
8 

Daniel Gómez-Toledano Martínez  Universidad de Alcalá 
