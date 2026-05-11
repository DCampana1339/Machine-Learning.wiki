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
