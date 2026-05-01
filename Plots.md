Los plots o diagramas son de las formas más eficientes de trabajar a la hora de analizar un dataset. Además, permite establecer relaciones entre los grupos de datos pertenecientes al dataset.

Para poder elaborar estos plots se hará uso de la librería **_matplotlib_** y se pueden guardar haciendo uso de la función:

``` python
savefig('path/file_name', format='format')
```
donde el formato predeterminado sera el PN. Además de su extensión **_pyplot_**.

## Scatter Plot

El scatter plot o gráfico de dispersión permite observar la relación entre dos variables numéricas. Se puede realizar de la forma
``` python
data.plot(kind='scatter', x='columna1', y='columna2')
```
Se puede crear esta gráfica si se cree que dos variables se encuentran relacionadas entre sí.

## Subplots

Para simplificar el espacio y el código, es posible crear una matriz que contenga un determinado número de gráficos según el tamaño de la matriz. Esto se puede realizar de la forma:

``` python
figure, axs = plt.subplot(n_filas, n_columnas, shareX = True, shareY = True)
```

## Histograma de Frecuencias
Diagrama que permite observar la distribución de frecuencias de una variable mediante un gráfico de barras viéndose la frecuencia en el eje vertical y los valores de los datos en el eje horizontal. Se puede llamar de la forma:

``` python
plt.hist(data['columna'], bins=n_divisiones)
```

Cabe resaltar que el parámetro _bins_ indica el número de divisiones del histograma. Además, se puede añadir a este un título y asignar etiquetas a cada eje.

``` python
plt.title('Titulo')
plt.xlabel('Nombre')
plt.ylabel('Nombre')
```

Si se desea saber el número de divisiones se puede aplicar la regla ed Sturges la cual tiene la fórmula:
$C = 1 + \log_2(M)$
Donde _C_s el número de divisiones y _M_ el tamaño de la muestra. Además, es importante truncar el resultado lo cual se puede lograr con la librería *_Numpy_*.

``` python
plt.hist(data['columna'], bins=int(np.ceil(1 + np.log2(M)))
```

## Boxplot
El boxplot o diagrama de caja y bigotes es un diagrama que muestra grupos de datos numéricos a través de sus cuartíles. Este diagrama posee la siguiente forma:

<img width="960" height="960" alt="image" src="https://github.com/user-attachments/assets/05e3b861-48f0-413e-8359-1f5b1e565754" />


Donde el primer cuartil deja por debajo el 25% de los casos, el límite superior de la caja (tercer cuartil) deja el 75% de los casos y la línea de en medio representa la mediana. Finalmente, las bolitas que se pueden encontrar en la zona de arriba y abajo fuera de los "bigotes" vienen a ser los casos atípicos.

Asimismo, las líneas que salen de la caja son conocidas como bigotes donde el bigote superior representa el máximo valor posible, mientras que el bigote inferior representa el mínimo valor posible. Además, la serie de puntos más allá de los bigotes son conocidos como valores atípicos que son alteraciones en los datos cuando se alejan mucho del resto de datos cuando se alejan mucho del resto de datos se representan de diversa forma y se debe evaluar si se descartan o no. El boxplot es útil cuando la distribución de una variable es asimétrica.

Se puede representar en código de la forma:

``` python
plt.boxplot(data['columna'])
```

Y también se le puede asignar título y etiquetas a sus ejes.