# Monotonic stack

## Complexity

- Time:
- Memory:

## Notes

- Encontrar la cantidad de elementos consecutivos entre los que cada elemento $v[i]$ es el mínimo.

- Si se quiere encontrar el intervalo en el que cada elemento es el máximo, introduce al stack como base `{mx,-1}` o `{mx,n}` y cambia las desigualdades de los `while`.

    - $\text{izquierda}[i]$: cantidad de elementos consecutivos a la izquierda estrictamente menores que $v[i]$, más $1$ (el propio elemento).

    - $\text{derecha}[i]$: cantidad de elementos consecutivos a la derecha menores que $v[i]$, más $1$ (el propio elemento).
## Code

```cpp

stack<pair<ll, ll>> s;
s.push({mn, -1});
for (int i = 0; i < n; i++)
{
    while (v[i] < s.top().first)
    {
        s.pop();
    }
    izquierda[i] = i - s.top().second;
    s.push({v[i], i});
}
while (!s.empty())
{
    s.pop();
}
s.push({mn, n});

for (int i = n - 1; i >= 0; i--)
{
    while (v[i] <= s.top().first)
    {
        s.pop();
    }
    derecha[i] = s.top().second - i;
    s.push({v[i], i});
}
```