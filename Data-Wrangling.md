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

Función que al ser ejecutada crea una serie de números los cuales asemejarán ser aleatorios mas tras una gran cantidad de números (millones), empezará a seguir un patrón, estos son conocidos como números pseudoaleatorios. Estos son importantes en el análisis predictivo, sobre todo en simulaciones de modelo probabilísticos para entender como actúa el modelo ante distintos casos generados de manera aleatoria.

Una forma útil de generar estos valores en Python es haciendo uso de la librería _numpy_ usando métodos por ejemplo:

``` python
number = np.random.randint(min, max) # Genera un numero entero aleatorio en un rango determinado
```

La forma clásica de generar un número aleatorio es entre 0 y 1 y se hace de la forma:
``` python
number = np.random.random()
```

Para otros métodos se puede usar el paquete _random_
``` python
number = np.randrange(min, max)
```

También se puede usar la función `shuffle` de **_numpy_** para mezclar los datos pertenecientes a una lista, o _choice_ para escoger un objeto.

``` python
np.random.suffle(a) # a es parámetro para una lista
np.random.choice(a)
```

Para poder fijar o acceder a los valores de un número aleatorio en concreto, es importante fijar la semila de la generación de datos aleatorios. Esto se logra de la forma:
``` python
np.random.seed(numero)
```
Es importante establecer semillas para poder reproducir diferentes experimentos y guardar sus resultados.

Cuando se habla de una variable aleatoria el conteo de cuantas veces ocurre esa variable para un valor en concreto se llama función de distribución de Probabilidad, siendo el histograma la mejor forma de representar esta función. Esta se puede definir por la función de distribución acumulada.

## Distribución Uniforme

<img width="644" height="378" alt="image" src="https://github.com/user-attachments/assets/97b002c8-e6fc-4397-9005-a2f7dbb36e0e" />

Dentro de 2 extremos a y b se tiene la misma probabilidad de que ocurran cualquiera de las variables que se encuentran en dicho rango, es decir, son equiparables. El área formada por la función de Distribución de Probabilidad (PDF) debe ser igual a 1.

En python, se pueden generar números con esta distribución de la forma:

``` python
data = np.random.uniform(min, max, n) # n es el tamaño de muestra
%matplotlib inline # Para observar la distribucion de datos mediante un histograma
plt.hist(data)
```

## Distribución normal

<img width="593" height="383" alt="image" src="https://github.com/user-attachments/assets/ac56e396-a5e0-4081-987e-ef2251b19dd7" />

También conocida como Distribución Gaussiana es una distribución que explica a medida que el número de muestras va aumentando la forma que van tomando los datos es de una Campana de Gauss. Los parámetros que guían esta distribución es la media y la desviación típica. La media suele ser 0 y la desviación estándar es 1.

En python, se puede generar esta distribución con la función `randn()`

``` python
data = np.random.randn(n_muestras)
x = range(min, max)
plt.plot(x, data)
```

## Simulación de Monte-Carlo

Teniendo un círculo de radio R, circunscrito en un cuadrado de lado 2R. Para calcular las probabilidades de elegir una variable y que esta se encuentre dentro del círculo se puede aplicar la siguiente operación:

$$
\frac{P(\text{Caer en círculo})}{P(\text{Caer en cuadrado})}
= \frac{\text{Área}(\text{Círculo})}{\text{Área}(\text{Cuadrado})}
= \frac{\pi R^2}{4R^2}
= \frac{\pi}{4}
$$

Esta simulación se puede realizar siguiendo los siguientes pasos:
1. Generar 2 números aleatorios x e y entre 0 y 1
2. Calcular $x^2 + y^2$
    * Si el valor es inferior a 1: Se encuentra dentro del círculo
    * Si el valor es superior a 1: Se encuentra fuera del círculo
3. Se calcula el número total de veces que están dentro del círculo y se divide entre el número total de intentos para obtener una probabilidad de caer dentro del círculo
4. Se usa dicha probabilidad para aproximar el valor de $\pi$
5. Se repite el experimento un número suficiente de veces para obtener diferentes aproximaciones de $\pi$
6. Se promedian aquellas aproximaciones para obtener un valor final

En python se puede realizar de la siguiente forma:

``` python
pi_avg = 0
n = number # number es el numero de muestras que se desea que tenga el experimento
pi_value_list = []

for i in range(k): # k es el numero de veces que se desea que se repita el experimento
    value = 0
    x = np.random.uniform(0, 1, n).tolist()
    y = np.random.uniform(0, 1, n).tolist()
    for j in range(n):
        z = np.sqrt(x[j]*x[j] + y[j]*y[j])
        if z < 1:
            value += 1
    float_value = float(value)
    pi_value = float_value * 4/n
    pi_value_list.append(pi_value)
    pi_avg = pi_value
pi = pi_avg/k

print(pi)
plt.plot(pi_value_list)
```

Se puede almacenar esta función con n y k como parámetros de esta.

## Generación de Dummy Data Frames

Lista de números aleatorios los cuales generan un df de valores aleatorios que ejemplifican y comprueban que los casos se ejecuten correctamente. Un ejemplo de creación es:

``` python
data = pd.DataFrame(
{
'A': np.random.randn(10)
'B': 1.5 + 2.5 * np.random.randn(10)
'C': np.random.uniform(5, 32, 10)
})
```

## Variables categóricas

Se cera un data frame con diversas categorías que se relacionarán con el df original para hacer un análisis categórico. Un ejemplo de aquello puede ser:
``` python
gender = ['Male', 'Female']
class = ['Poor', 'Middle Class', 'Rich']
gender_data = []
class_data = []

for i in range(0, 500):
    gender_data.append(np.random.choice(gender))
    class_data.append(np.random.choice(class))
n = 500
height = 160 + 30*np.random.randn(n)
age = 30 + 12*np.randon.randn(n)

data = pd.DataFrame(
{
'Gender': gender_data,
'Economic Status': class_data,
'Height': height,
'Age': age
})
```
## Agrupación de Datos

Se realiza un agrupamiento de datos en base a una categoría en específico. Por ejemplo:

``` python
grouped_gender = data.groupby('Gender')
grouped_gender.groups

for names, groups in grouped_geneder:
    print(names)
    print(groups)
```

En ese ejemplo se imprime el df dividido por categoría (Male y Female). También se puede imprimir solo los valores en los que aparezca una categoría sleeccionada de la forma:

``` python
grouped_gender.get_group('female')
```

También se puede agrupar más de una columna, en este caso se crearán tantas categorías como combinaciones posibles entre las categorías (sin repetir) de las columnas.

``` python
double_group = data.groupby(['Gender', 'Economic Status'])

for names, groups in double_group:
    print(names)
    print(groups)
```

## Agregación de Datos:

Se entiende por agregar el aplicar una función a todos y cada uno de los grupos a la vez y obtener un resultado para ese grupo en particular.

### Operaciones sobre datos agrupados

* `sum()`: Suma todos los datos pertenecientes a una categoría
* `mean()`: Devuelve el promedio de los datos pertenecientes a alguna categoría
* `size()`: Devuelve el tamaño de muestras de datos pertenecientes a alguna categoría
* `describe()`: Devuelve todos los estadísticos básicos sobre alguna categoría

Es importante recalcar que los grupos `groupby()`se pueden tratar como cualquier dataframe. También se puede aplicar más de una operación a la vez y en las columnas deseadas con el método `agregate()`. Además, que se pueden solicitar con las operaciones personalizadas mediante funciones lambda y especificar funciones para todas las variables.

## Filtrado de Datos

Se puede filtrar elementos en base a ciertas propiedades de los grupos. Esto se puede hacer mediante la función `filter()` y una función lambda.

``` python
double_group['Age'].filter(lambda x: x.sum()>2400) # Entrega los valores que cumplen la condicion
```

### Transformación de variables

También se puede usar el método `transform()` para hacer una transformación matemática a los elementos de una columna numérica

``` python
zscore = lambda x: (x - x.mean())/x.std()
double_group.transform(zscore) # Entrega todos los datos estandarizados, es decir, si se grafican estos valores entrega una Campana de Gauss

fill_na_mean = lambda x: x.fillna(x.mean()) # Rellenar los valores NaN con el promedio
double_group.transform(fill_na_mean)
```

### Operaciones diversas
* `.head(1)`: Devuelva la primera ocurrencia de cada categoría
* `.tail(1)`: Devuelva la última ocurrencia de cada categoría
* `.nth(n)`: Devuelva la n-ésima ocurrencia de cada categoría
* `.sort_values(['columnaA', 'columnaB'])`: Ordena las columnas segun lo que se pida

## Conjunto de Entrenamiento y Testing

Dividir un dataframe en un conjunto de entrenamiento y testing es común en Machine Learning. Un dataset se divide en:

### Training Dataset:
Dataset con el cual se determinan parámetros y cálculos con el cual se entrenará el modelo

### Testing Dataset
Dataset con el cual se verifica la eficacia del modelo y se usa para realizar pruebas. Obteniendo un porcentaje de fiabilidad

Estos modelos previenen que exista problemas como overfitting, que indica cuando un modelo se adapta bastante bien a un dataset, pero con nuevos datos del mismo tipo, no predice correctamente o no sabe como actuar con este. Para poder realizar esto, se puede perfectamente dividir el dataset por porcentajes. Para ello se utilizará la librería *_sklearn_*. Existen varios métodos para hacer ello:

### Usando distribucion normal

``` python
import pandas as pd
data = pd.read_csv('../dataset/archivo.txt')
n = len(data)

a = np.random.randn(n)    # Definir un conjunto de numeros aleatorios que siguen la distribucion normal
plt.hist(a)               # Graficar para comprobar

check = (a<0.8)           # Establecer la condicion de todos los numeros aleatorios menos a 0.8
plt.hist(check)           # Graficar para comprobar

training = data[check]    # Establecer el training dataset con los numeros aleatorios que cumplan la condicion
testing = data[~check]    # Establecer el testing dataset con los numeros aleatorios que no cumplan la condicion
```
### Libreria sklearn

``` python
from sklearn.cross_validation import train_test_split

train, test = train_test_split(data, test_size=0.2) # Separa los datos del dataset entre training y testing
```

### Usando shuffle
``` python
import numpy as np
import sklearn

data = sklearn.utils.shuffle(data) # Mezclar los datos
cut_id = int(0.75*len(data))       # Determinar indice de corte
train_data = data[:cut_id]         # Datos desde el primero hasta el 75% de los datos
test_data = data[cut_id+1:]        # Datos desde el 75% de los datos hasta el ultimo
```
## Concatenar datasets por filas

En caso de que existan varios datasets pertenecientes a una misma base de datos conjunta, se deben concatenar los datos para poder analizar estos. Para poder concatenar estos datos se hace lo siguiente:

``` python
import pandas as pd

data1 = pd.read_csv('../dataset/archivo1.txt')
data2 = pd.read_csv('../dataset/archivo2.txt')

data_merged = pd.concat([data1, data2], axis=0)
```

Este metodo concatena los datasets uno encima de otro. Se le conoce como data scrambling. Para concatenar muchos más datasets, a nivel de cientos o miles, se puede desarrollar de la forma:

``` python
import pandas as pd

# Primer paso, cargar el primer dataset para leer los datos

data = pd.read_csv(../datasets/001.csv)
data.shape

# Hacer un bucle para recorrer todos los fichero,
# Tener una consistencia en el nombre de los ficheros
# Importar uno por uno y apendizarlos al final del primer fichero
# Repetir bucle

filepath = '../datasets'

for i in range(2, 333): # Sabiendo el rango de tamano de datos
    # Determinar nombre del archivo
    if i < 10:
        filename = '00'+str(i)
    elif i < 100:
        filemane = '0'+str(i)
    else: 
         filename = str(i)
    
    file = filepath + filename + '.csv'           # Crear el nombre
    temp_data = pd.read_csv(file)                 # Importar fichero
    
    data = pd.concat([data, temp_data], axis = 0) # Apendizar fichero al anterior
```

## Joins de datasets

A veces es requerido poder combinar los datos de dos columnas que no coinciden en el mismo tipo de columnas entre si, pero que si es importante que en ciertos números de datos ya sea de una categoría especifica o mas hay un identificador especifico que es importante, ante lo cual se tiene que hacer joins para juntar estas categorías y hacer un mejor análisis.

``` python


filepath = '../datasets'

data_main = pd.read_csv(filepath + 'archivo.csv', encoding='formato')
data_2 = pd.pd.read_csv(filepath + 'archivo2.csv', encoding='formato')

data_merge = pd.merge(left = data_main, right = data_2, left_on='Columna', right_on='Columna') # Mezcla ambos datasets con los datos de sus filas
                                                                                               # y añade columnas faltantes

# Para evitar duplicados
data_merge_dp = data_merge.drop_duplicates(subset='Columna')
```

## Tipos de joins

### Inner Join
Devuelve un dataframe con las filas que tienen valor tanto en el primer como en el segundo data frame que estamos uniendo
El número de filas será igual al número de filas comunes que tengan ambos data sets
**Ejemplo:**
* A tiene 50 filas
* B tiene 60 filas
* Ambos comparten 30 filas
* A Inner Join B tendrá 30 filas
Básicamente es la intersección de dos conjuntos

``` python
merged_inner = pd.merge(left = data_main, right = data_2, how = 'inner', left_on = 'Columna', right_on = 'Columna')
```

### Left Join
Devuelve un data frame con las filas que tuvieran un valor en el dataset de la izquierda, sin importar si tienen correspondencia en el de la derecha o no. Las filas del data frame final que no correspondan a ninguna fila del data frame derecho, tendrán NA's en las columnas del data frame derecho. El número de filas será igual al número de filas del data frame izquierdo.
**Ejemplo:**
* A tiene 60 filas
* B tiene 50 filas
* A Left Join B tendrá 60 filas
Básicamente es el dataset de la izquierda más su intersección

``` python
merged_inner = pd.merge(left = data_main, right = data_2, how = 'left', left_on = 'Columna', right_on = 'Columna')
```

### Right Join
Devuelve un data frame con las filas que tuvieran un valor en el dataset de la derecha, sin importar si tienen correspondencia en el de la izquierda o no. Las filas del data frame final que no correspondan a ninguna fila del data frame izquierdo, tendrán NA's en las columnas del data frame derecho. El número de filas será igual al número de filas del data frame derecho.
**Ejemplo:**
* A tiene 60 filas
* B tiene 50 filas
* A Left Join B tendrá 50 filas
Básicamente es el dataset de la izquierda más su intersección

``` python
merged_inner = pd.merge(left = data_main, right = data_2, how = 'right', left_on = 'Columna', right_on = 'Columna')
```

### Outer Join
Devuelve un dataframe con todas las filas de ambos, reemplazando las ausencias de uno o de otro con Nas en la región específica. Las filas del data frame final que no correspondan a ninguna fila del data frame derecho, o izquierdo, tendrán Nas en las columnas del data frame derecho o izquierdo. El número de filas será igual al máximo número de filas de ambos data frames.
**Ejemplo:**
* A tiene 60 filas
* B tiene 50 filas
* A y B comparten 30 filas
* A Outer Join B tendrá 60+50-30= 80 filas
Básicamente es la unión de los datasets

``` python
merged_inner = pd.merge(left = data_main, right = data_2, how = 'outer', left_on = 'Columna', right_on = 'Columna')
```

## Eliminar Datos de Datasets

Se puede realizar esta acción mediante filtros y eliminando casos específicos.

``` python
data_erased = data[(~data['Columna'].isin(arreglo_valor)) & (data['Columna'] != 'valor')]
```