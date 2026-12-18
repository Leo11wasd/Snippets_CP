# Divide and conquer dp optimization

## Complexity

- Time: $O(kn\log {n})$
- Memory:

## Notes

### **Cómo reconocer la optimización de DP con Divide & Conquer**

Una forma común de esta programación dinámica es:

$$
dp[k][i] = \min_{j<i}\left\{dp[k-1][j]+cost(j,i)\right\}
$$

donde queremos calcular la DP para $k$ grupos o segmentos y $i$ posiciones.

La pregunta clave es si **el punto óptimo de transición es monótono**:

$$
opt[k][i] \leq opt[k][i+1]
$$

En otras palabras, conforme aumenta $i$, el valor de $j$ que proporciona la mejor transición nunca se desplaza hacia la izquierda.

Si se cumple esta propiedad, podemos calcular una fila completa de la DP utilizando Divide & Conquer:

- Calcular la respuesta para el punto medio (`mid`).
- Buscar $j$ únicamente dentro del intervalo $[optL,optR]$.
- Una vez encontrado el mejor $j=opt$:
  - Resolver recursivamente la mitad izquierda con $j\in[optL,opt]$.
  - Resolver recursivamente la mitad derecha con $j\in[opt,optR]$.

Esto reduce la complejidad de calcular una fila de $O(n^2)$ a $O(n\log n)$, obteniendo una complejidad total de $O(kn\log n)$.

**Criterios para reconocer esta optimización:**

1. La DP tiene la forma `dp[k][i] = min/max sobre j < i`.
2. Existen muchos puntos de transición posibles $j$, lo que hace que la solución ingenua tenga una complejidad de $O(kn^2)$.
3. El costo de una transición `cost(j,i)` puede calcularse eficientemente.
4. Lo más importante: el valor óptimo de $j$ es **monótono** conforme aumenta $i$.

La monotonía generalmente se deriva de alguna característica de la función `cost`, frecuentemente relacionada con la **desigualdad cuadrangular (Quadrangle Inequality) o la propiedad de Monge**. Si puedes demostrar esta monotonía, la optimización de DP con Divide & Conquer es una buena candidata.

## Code

```cpp
void dnc(int k, int l, int r, int optl, int optr)
{
    if (l > r)
        return;
 
    int mid = l + ((r - l) / 2);
    // pair<int, int> best = {1e17, optl};
    int best, idx;
    best = dp[optl][k - 1] + cost[optl + 1][mid];
    idx = optl;
    for (int i = optl; i <= min(mid - 1, optr); i++)
    {
        if (best > dp[i][k - 1] + cost[i + 1][mid])
        {
            best = dp[i][k - 1] + cost[i + 1][mid];
            idx = i;
        }
    }
 
    dp[mid][k] = best;
 
    dnc(k, l, mid - 1, optl, idx);
    dnc(k, mid + 1, r, idx, optr);
}


//en main, precalculamos dp[i][1]
for (int i = 0; i < n; i++)
{
    dp[i][1] = cost[0][i];
}
//calculamos el resto
for (int i = 2; i <= k; i++)
{
    dnc(i, 0, n - 1, 0, n - 2);
}
//imprimimos res
cout << dp[n - 1][k] << "\n";

 
```