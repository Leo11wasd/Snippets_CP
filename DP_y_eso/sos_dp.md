# Sum Of Ssubsets dp

## Complexity

- Time:
- Memory:

## Notes


Dada una lista de $n$ enteros, tu tarea es calcular, para cada elemento $x$:

- **a)** La cantidad de elementos $y$ tales que $x \mid y = x$ (submáscaras de $x$).
- **b)** La cantidad de elementos $y$ tales que $x \mathbin{\&} y = x$ (supermáscaras de $x$).
- **c)** La cantidad de elementos $y$ tales que $x \mathbin{\&} y \neq 0$ (elementos que comparten al menos un bit encendido con $x$).

Donde `|` y `&` son operadores bitwise.
## Code

```cpp

   ll n, val;
   cin >> n;
   vector<ll> a(3e6 + 2, 0), b(3e6 + 2, 0), v(n);
   for (int i = 0; i < n; i++)
   {
       cin >> val;
       a[val]++;
       b[val]++;
       v[i] = val;
   }
   for (int i = 0; i < 20; ++i)
   {
       for (int mask = 0; mask < (1 << 20); ++mask)
       {
           if ((mask & (1 << i)))
               a[mask] += a[mask ^ (1 << i)];
       }
   }
   for (int i = 0; i < 20; ++i)
   {
       for (int mask = 0; mask < (1 << 20); ++mask)
       {
           if ((mask & (1 << i)) == 0)
               b[mask] += b[mask | (1 << i)];
       }
   }
   for (int i = 0; i < n; i++)
   {
       // a[v[i]]      b[v[i]]     c[v[i]]
       cout << a[v[i]] << " " << b[v[i]] << " " << n - a[((1 << 20) - 1) ^ v[i]] << "\n";
   }
```