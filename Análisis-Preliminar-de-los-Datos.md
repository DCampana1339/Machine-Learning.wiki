## Resumen de los Datos, Dimensiones y Estructuras

Se conoce un método para obtener los valores que se evalúan en la tabla este es `data.columns.values`

Asimismo, existe el método `.shape` para acceder al número de filas y columnas.

También existe el método `.describe()` el cual devuelve por columna una serie de estadísticas las cuales son:
* **count:** Cantidad de datos analizados
* **mean:** Promedio de datos analizados
* **min:** Valor mínimo hallado
* **25%:** Dato hallado al ordenar de manera creciente
* **50%:** Dato hallado al ordenar de manera creciente
* **75%:** Dato hallado al ordenar de manera creciente
* **max:** Valor máximo hallado

Para observar el tipo de dato presente en cada columna se usa el parámetro `.dtypes`

## Valores Faltantes en los Datasets

Para poder identificar si faltan datos en una columna de un dataset, se puede hacer uso de la función:

``` python
pd.isnull(data['columna'])
```

Esta función arrojará booleanos correspondientes a cada fila perteneciente a la columna colocando _False_ en caso que falten datos. Si se desea hacer al revés se puede usar:

``` python
pd.notnull(data['columna'])
```

Si falta un valor en un dataset este puede aparecer de la forma _NaN_ (Not a Number) o _None_. Estos pueden faltar debido a casos tales como un error durante la extracción o recolección de datos.

Es importante resaltar que si faltan datos en una columna no se podrán realizar varias funciones con esta por lo que mejor sería eliminar o reemplazar aquellos datos.

## Manejo de Datos Faltantes

La primera opción que se puede realizar es directamente eliminando las filas del dataset donde falten datos o eliminando aquella columna.

Para eliminar estos componentes se puede hacer uso de la función:

``` python
dropna(axis="0.1", how="all.any")
``` 

Donde el parámetro axis indica el eje siendo 0 el horizontal (filas) y el 1 el vertical (columnas). Además, el parámetro _how_ indica como se evaluarán las filas y columnas que deben ser evaluadas siendo _all_ que solo se eliminará una fila o columna si todos sus valores son _NaN_ mientras que _any_ eliminará si al menos existe un valor que contenga _NaN_.

El siguiente método es reemplazar los valores faltantes de una manera que no afecte al dataset. Rellenando con números o strings.

Para realizar esta función se hace uso de _fillna(), función la cual se puede usar sobre todo el dataset a alguna columna en específico. Esta función identifica los valores en los que falten datos y se reemplaza por lo que se desee, como un 0, el promedio de los datos o un string como "Desconocido". Cabe resaltar que esta función no sobreescribe los datos a menos que se especifique. Un ejemplo de esto puede ser:

``` python
data['columna'].fillna(data['columna'].main()
```

Asimismo, la función posee el parámetro _method_ donde se puede especificar como reemplazar valores; por ejemplo, se tiene _ffil_ de forma que los valores no nulos se copien hacia adelante en caso de encontrar un valor nulo. _bfill_ hace que los calores nulos se llene con el siguiente valor no nulo.

## Variables dummy

Las variables categóricas (cualitativas) pueden ser representadas de otra forma si presentan dos o más categorías. A esta representación se le conoce como suelen tomar dos valores 0 y 1, donde el 0 indica que la variable no pertenece a una categoría, mientras que el 1 si.

Esta variable se puede determinar de la siguiente forma:

``` python
pd.get_dummies(data['columna'], prefix='columna')
```

Si se deseara crear una función para crear variables dummy y agregarlas al dataframe como columna se puede realizar de la siguiente forma:

``` python
def createDummies(df, var_name): # Se crea funcion siendo df el dataframe y var_name la columna
    dummy = pd.get_dummies(df[var_name], prefix=var_name)
    df = df.drop(var_name, axis=1)
    df = pd.concat([df, dummy], axis=1) # Se elimina la columna original y se reemplaza por la columna dummy
    return df
```