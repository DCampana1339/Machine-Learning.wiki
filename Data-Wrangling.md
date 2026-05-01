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

Este ultimo tambien se puede hacer con:

``` python
sublist = tolist(set(all_cols) - set(quit_cols))
```