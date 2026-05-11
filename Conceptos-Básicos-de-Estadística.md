## Muestreo aleatorio y el teorema central del límite

Se toma una muestra aleatoria de la población tratando de que los individuos sean elegidos con una probabilidad diferente cada uno. Esta es una muestra aleatoria simple, de tamaño _n_. La mejor forma de tomar este valor aleatorio, es buscando donde se encuentra la mayor concentración de datos haciendo uso del teorema central del límite. Estos se encuentran en la mayor distribución de datos siguiendo usualmente una distribución normal. La media de la muestra tomada también seguirá una distribución normal.

## Contrastes de hipótesis
*H0:* Hipótesis nula. Es la que se busca defender.
*H1:* Hipótesis alternativa. Hipótesis la cual se busca determinar si es verdadera o falsa en base a un estudio estadístico.

Método:
1. Determinar si la población tiene una media $\mu$ = $\mu$ 0
2. Si $\sigma$ es conocida:
    Se puede aplicar el Teorema Central del límite
        $Z = \frac{\bar{X}-\mu}{\frac{\sigma}{\sqrt{n}}}$
3. Si $\sigma$ es desconocida:
    Se estima primero la desviación típica:  
        $S=\frac{\sum{(Xi-\mu\bar{x})^2}}{n-1} \rightarrow \sigma$  
    y los datos se distribuyen segun la distribucion t:  
        $t=\frac{\bar{X}-\mu}{\frac{S}{\sqrt{n}}}$  

<img width="260" height="240" alt="image" src="https://github.com/user-attachments/assets/9fb3e30f-489a-48aa-9173-3ee6816e70b1" />

P(X<Z1) = p1  
P(X<Z2) = p2  
P(X>Z1) = 1 - p1  
P(X>Z2) = 1 - p2  

Existen intervalos de confianza que indica donde va a encontrarse la variable aleatoria, esto se realiza tomnando en cuenta la desviacion estantar y el promedio.

<img width="251" height="185" alt="image" src="https://github.com/user-attachments/assets/8efa4692-4643-432c-a1da-c5b04c59876a" />

Z0: Estadístico de contraste  
p - valor = P(X>Z0)  
$\alpha$: El nivel de significación  

p-valor > $\alpha$ $\rightarrow$ Mi estudio me da razones para aceptar la hipótesis nula y rechazar la alternativa  

p-valor < $\alpha$ $\rightarrow$ Tenemos evidencias para rechazar la hipótesis nula y aceptar a alternativa como valida

<img width="353" height="184" alt="image" src="https://github.com/user-attachments/assets/8691355f-6406-49d6-9e56-ac7fe62065ea" />
<img width="366" height="191" alt="image" src="https://github.com/user-attachments/assets/585c3421-5713-49bd-bd24-2dfaf78dfa43" />

Se puede concluir si se acepta o rechaza la hipótesis nula de dos formas:
Comparando estadísticos  
Comparando p-valor con el nivel de significación  

En resumen  
1. Definir hipótesis nula y alternativa uni o bilateral
2. Tomar una muestra aleatoria de tamaño n y calcular el valor del estimador
3. Calcular el estadístico de contraste Z-valor o t-valor
4. Calcular el p-valor asociado
5. Comparar p-valor y nivel de significación y decidir

## Test de la Chi Cuadrado

$X^2 = \sum_{i=1}^{n} \frac{(Oi-Ei)^2}{Ei}$