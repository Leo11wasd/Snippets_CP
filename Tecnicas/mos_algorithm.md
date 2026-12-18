# Mo's algorithm

## Complexity

- Time:$O((N+Q)\sqrt{N})$

## Notes

Cuando tenemos un problema en el que debemos responder consultas sobre rangos de un arreglo y se cumplen las siguientes condiciones:

- **Expandir el subarreglo:** obtener la respuesta para el subarreglo $[l-1,r]$ o $[l,r+1]$ a partir de la respuesta del subarreglo $[l,r]$, idealmente en tiempo $O(1)$.
- **Contraer el subarreglo:** obtener la respuesta para el subarreglo $[l+1,r]$ o $[l,r-1]$ a partir de la respuesta del subarreglo $[l,r]$, idealmente en tiempo $O(1)$.
- Las consultas pueden responderse de manera offline.

Podemos ordenar las consultas estratégicamente de tal manera que sea posible responderlas utilizando únicamente operaciones de contracción y expansión.

Podemos dividir el arreglo en bloques de tamaño $\sqrt{N}$ y responder las consultas dependiendo del bloque en el que comienza cada una.

Primero responderemos todas las consultas cuyo índice izquierdo pertenezca al bloque $0$, después todas aquellas cuyo índice izquierdo pertenezca al bloque $1$, y así sucesivamente.

Además, debemos responder las consultas de cada bloque en un orden particular: ordenadas por su índice derecho.

- https://cp-algorithms.com/data_structures/sqrt_decomposition.html#mos-algorithm

## Code

```cpp
void remove(ll idx, vector<ll> &v) {}
void add(ll idx, vector<ll> &v) {}
ll get_answer() {}

ll block_size; // no olvides inicializarlo en sqrt(n)

struct Query
{
    ll l, r, idx;
    bool operator<(Query other) const
    {
        if (l / block_size != other.l / block_size)
            return l / block_size < other.l / block_size;
        return ((l / block_size) & 1) ? (r > other.r) : (r < other.r);
    }
};

vector<ll> mo_s_algorithm(vector<Query> queries, vector<ll> &v)
{
    vector<ll> answers(queries.size());
    sort(queries.begin(), queries.end());

    // TODO: initialize data structure

    ll cur_l = 0;
    ll cur_r = -1;
    // invariant: data structure will always reflect the range [cur_l, cur_r]
    for (Query q : queries)
    {
        while (cur_l > q.l)
        {
            cur_l--;
            add(cur_l, v);
        }
        while (cur_r < q.r)
        {
            cur_r++;
            add(cur_r, v);
        }
        while (cur_l < q.l)
        {
            remove(cur_l, v);
            cur_l++;
        }
        while (cur_r > q.r)
        {
            remove(cur_r, v);
            cur_r--;
        }
        answers[q.idx] = get_answer();
    }
    return answers;
}
```