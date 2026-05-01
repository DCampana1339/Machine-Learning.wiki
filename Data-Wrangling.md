Es el proceso de transformar y mapear datos de un dataset raw en otro formato con la intención de hacer lo más apropiado para una variedad de propósitos posteriores.

## Creación de un Subconjunto de Datos:

Permite extraer un determinado número de columnas para no trabajar con todos los datos que se consideren innecesarios. El tipo de objeto retornado es de tipo series en caso de una sola columna, sino será de tipo Dataframe.

``` python
subset = data['columna'] # Para una sola columna
subset = data[['columna1', 'columna2', ..., 'columnan']] # Para varias columnas
```

También se puede elegir que columnas no se desean

``` python
quit_cols = ['col1', 'col2', ..., 'coln'] # Columnas no deseadas
all_cols = data.columns.values.tolist() # Todas las columnas del DF
sublist = [x for x in all_cols if x not in quit_cols] # Eliminar columnas no deseadas
subset = data[sublist] # Crea el nuevo DF
```

Este último también se puede hacer con:

``` python
sublist = tolist(set(all_cols) - set(quit_cols))
```

Adicionalmente, se puede elegir el rango de datos que se desea que aparezca

``` python
data[min:max] # Rango se elige entre un minimo y maximo
data[data['columna'] > condicion] # Solo se muestran las filas que cumplen la condicion
```

Asimismo, se puede elegir más de una condición haciendo uso de las compuertas _AND (&)_ u _OR (|)_.

Para hacer un filtro tanto en filas como columnas, se puede realizar usando 2 corchetes como parámetros, el primero correspondiente a las columnas, y el segundo a las filas. La segunda opción es usar el método `fix[filas, columnas]` (Funciona pero es obsoleto) o `loc[filas, columnas]` (Para especificar por etiqueta) y `iloc[filas, columnas]` (Para especificar por posicion).

Se puede crear una columna nueva de la forma:

``` python
data[columna] = data[columna] operacion [columna2]
```

## Generación Aleatoria de Datos