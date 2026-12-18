# Venice technique (version set)

## Complexity
### add
- Time: $O(\log{N})$
### remove
- Time: $O(\log{N})$
### updateAll
- Time: $O(1)$

## Notes

Cuando queremos responder consultas de la siguiente forma:

- Agregar un elemento a un multiset.
- Eliminar un elemento del multiset.
- Sumar $v$ a todos los elementos que se encuentran actualmente en el multiset.
- Obtener el máximo o mínimo del multiset.

En lugar de utilizar una estructura de datos compleja o modificar alguna otra para soportar estas operaciones, podemos utilizar un simple multiset y pensar en la siguiente analogía:

En vez de agregar o eliminar números, pensemos en construir y demoler edificios. La operación de sumar $v$ a todos los elementos se convierte en agregar o eliminar $v$ pisos de todos los edificios.

En lugar de recorrer cada edificio eliminando pisos individualmente, podemos reducir su altura efectiva inundando $v$ pisos (de ahí el nombre de la técnica, **Venice Technique**).

Mantenemos un multiset y una variable `water_level` que representa el nivel del agua, para reproducir esta misma idea con los elementos de nuestro multiset.

- https://codeforces.com/blog/entry/58316

## Code

```cpp
struct vset
{
    multiset<ll> S;
    ll water_level = 0;
    void add(ll v)
    {
        S.insert(v + water_level);
    }
    void remove(ll v)
    {
        // error si v+water_level no esta en el set.
        S.erase(S.find(v + water_level));
    }
    void updateAll(ll v)
    {
        water_level += v;
    }
    ll getMin()
    {
        return *S.begin() - water_level;
    }
    ll size()
    {
        return S.size();
    }
};
```