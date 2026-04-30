Para poder analizar datos, es necesario tomar en cuenta que se puede trabajar con diversos tipos de frames, que pueden venir en diferentes formatos. Lo que los hace únicos es la forma en la que se separan los datos, pues esto puede ser mediante comas, puntos y comas, tabuladores, etc. Esto se usa para serparar ficheros. 

Para cargar un fichero, se hace uso de la librería **_pandas_**, la cual puede cargar diversos ficheros mediante la función:

``` python
pd.read_formato('direccion_fichero')
```

Para saber el número de filas y columnas de una tabla se puede realizar de la siguiente forma:

**Columnas:**
``` python
data = pd.read_formato('direccion_fichero')
cols = data.readline().strip(',') # Se eliminan los espacios en blanco y se determina la forma en la que se dividirá el fichero
n_cols = len(cols) # Se obtiene el numero de columnas segun como se ha dividido el fichero
```

**Filas:**
``` python
data = pd.read_formato('direccion_fichero')
counter = 0 # Contador
main_dict = {} # Diccionario

for col in cols:
    main_dict[col] = [] # Se determina que las columnas se encontraran dentro del diccionario

for line in data:
    values = line.strip.split(',') # Se limpian las columnas, se separa por comas y luego se hace que por cada valor perteneciente a la columna
    for i in range(len(cols)):     # con mayor cantidad de elementos se agregue 1 al contador
        main_dict[cols[i]]
    counter += 1
```

Sin embargo, no todos los ficheros usan la coma como separador. Uno de los más comunes es el separador "/t". Asimismo, el método _open_ posee varios modos:
* **'r':** De lectura
* **'w':** De escritura
* **'a':** De append
* **'x':** De crear
Además, se puede especificar como se usará el fichero, ya sea _"t"_ de texto o _"b"_ de binario (Para imágenes por ejemplo). El modo _"w"_ hará que el contenido del fichero original se pierda, pues crea y superpone un nuevo fichero.

## **Lectura de URL**

Para leer un datasheet desde una URL, se puede usar la función _read_csv_ con la URL de parámetro o haciendo uso de la librería **_urllib3_** de la forma:
``` python
http = urllib3.PoolManager() # Se habilita las peticiones
r = http.request('GET', URL) # Se indica el tipo de peticion y el URL donde se quiere hacer la peticion
r.status
r.data
```

## **Carga de Datos de una Hoja de Cálculo**

Para cargar archivos de formato xls y xlsx se usa la función:

``` python
pd.read_excel('path', 'sheet')
```

Se puede crear el mismo fichero en diferentes formatos como xls, csv o json haciendo uso de funciones de **_pandas_** como:
``` python
data.to_csv('path/name')   # Para CSV
data.to_excel('path/name') # Para Excel
```