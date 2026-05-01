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
