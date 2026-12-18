# Floyd-Warshall

## Complexity

- Time: $O(v^3)$
- Memory:

## Notes

- La idea es resolver de manera progresiva el problema. En el paso $k$, el arreglo respuesta $d[i][j]$ contendrá la distancia más corta del nodo $i$ al nodo $j$ pasando únicamente por nodos con índice $\leq k$ (sin considerar los extremos).

  Inmediatamente antes del paso $k$, $d[i][j]$ contiene la distancia más corta entre $i$ y $j$ únicamente considerando nodos intermedios entre $1$ y $k-1$.

  Podemos decir que en el momento $k$, algunos caminos se mantendrán y por tanto $dp[i][j]$ no cambia, mientras que otros pasan por el nuevo nodo intermedio $k$ y luego siguen hacia su destino desde ahí pasando por nodos todos distintos de $k$ (y por tanto ya considerados en el valor actual de $d[i][j]$).

  Entonces:

  $$
  d[i][j] = \min\left(d[i][j],\ d[i][k]+d[k][j]\right)
  $$

- También se puede utilizar el mismo código para recuperar el camino más corto de cualquier pareja de nodos.

  Creemos el arreglo $prev[i][j]$ que se modifica con $k$ cada que:

  $$
  d[i][j] > d[i][k]+d[k][j]
  $$

  (cuando efectivamente el camino más corto pasa por $k$) durante el proceso de construcción de $d$.

  Entonces, sabemos que en el camino más corto de $i \rightarrow j$, iniciamos en $i$, terminamos en $j$ y en el medio pasamos por:

  $$
  p[i][j]=k
  $$

  Luego, podemos resolver recursivamente el mismo problema para el camino más corto de $i \rightarrow k$ y el de $k \rightarrow j$ y luego incorporar esas respuestas en la del camino general.
## Code

```cpp
for (int k = 0; k < n; ++k)
{
    for (int i = 0; i < n; ++i)
    {
        for (int j = 0; j < n; ++j)
        {
            d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
        }
    }
}


// Por si hay pesos negativos
for (int k = 0; k < n; ++k)
{
    for (int i = 0; i < n; ++i)
    {
        for (int j = 0; j < n; ++j)
        {
            if (d[i][k] < INF && d[k][j] < INF)
                d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
        }
    }
}
```