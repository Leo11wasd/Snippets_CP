# Ternary search
La formulación típica de un problema que puede resolverse mediante búsqueda ternaria es la siguiente: dada una función convexa o cóncava, encontrar su mínimo o máximo.

Las funciones convexas o cóncavas univariadas tienen forma de U o de U invertida. Para un único valor de $x$, satisfacen alguna de las siguientes condiciones:

$$
f(x-\epsilon)\leq f(x)\geq f(x+\epsilon)
$$

o bien:

$$
f(x-\epsilon)\geq f(x)\leq f(x+\epsilon)
$$

En problemas de programación competitiva, evaluar $f(x)$ suele ser computacionalmente barato o sencillo de implementar, pero no es factible hacerlo para todos los valores de $x$ dentro de un intervalo de interés.

Si sabemos que nuestra función es convexa o cóncava, podemos encontrar $x$ utilizando un enfoque similar al de la búsqueda binaria:

- Elegir dos elementos $m_1,m_2\in[L,R]$, donde $[L,R]$ es el intervalo actual.
- Evaluar $f(m_1)$ y $f(m_2)$.
- Verificar si $f(m_1)<f(m_2)$.
- Reducir el intervalo dependiendo del resultado de la comparación y de la forma de $f$.
## Complexity

- Time: $O(\log_3{N})$

## Notes

- https://cp-algorithms.com/num_methods/ternary_search.html

## Code

```cpp
double ternary_search(double l, double r)
{
    // en lugar de eps, se pueden realizar iteraciones
    // para limites de precisión de 10^-6
    // 200 o 300 iteraciones suelen ser susficientes
    double eps = 1e-9; // limite del error
    double m1, m2, f1, f2;
    while (r - l > eps)
    {
        m1 = l + (r - l) / 3;
        m2 = r - (r - l) / 3;
        // evaluar la funcion en los dos puntos
        f1 = func(m1);
        f2 = func(m2);
        if (f1 < f2)
            l = m1;
        else
            r = m2;
    }
    return func(l);
}
// sobre un espacio entero
ll lo = -1, hi = n;
while (hi - lo > 1)
{
    ll mid = (hi + lo) >> 1;
    if (f(mid) > f(mid + 1))
        hi = mid;
    else
        lo = mid;
}
// lo + 1 is the answer
```