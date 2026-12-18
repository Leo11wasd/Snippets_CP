# Matrix exponentiation

## Complexity

- Time: $O(k^3 log n)$
- Memory:

## Notes

En el contexto de la programación competitiva, es útil para:

- Calcular recurrencias lineales.
  - Creamos una matriz $A$ tal que:

    $$
    A \cdot v(i) = v(i+1)
    $$

    donde $v(i)$ es un vector que contiene:

    $$
    v(i) =
    \begin{pmatrix}
    f(i) \\
    f(i-1) \\
    f(i-2) \\
    \vdots \\
    f(i-k)
    \end{pmatrix}
    $$

    si nuestra recurrencia depende de los $k$ valores anteriores. La matriz $A$ contendrá en las posiciones pertinentes los coeficientes por los que hay que multiplicar para obtener el vector $v(i+1)$.

- Contar caminos o calcular probabilidades sobre grafos.
  - Elevar la matriz de adyacencia a la potencia $n$ nos deja con una matriz donde la entrada $(i,j)$ tiene la cantidad de caminos que inician en $i$, terminan en $j$ y pasan por $n$ aristas.

    Cuando los valores en las aristas representan la probabilidad de moverse de un nodo a otro, la entrada $(i,j)$ de la matriz elevada a la potencia $n$ tiene la probabilidad de que un camino de longitud $n$ inicie en $i$ y termine en $j$.

- Calcular el camino más corto que pasa por $k$ aristas en un grafo ponderado.
  - Se modifica la operación de multiplicación por:

    $$
    c[i][j] = \min\left(c[i][j],\ a[i][k]+b[k][j]\right)
    $$

## Code

```cpp
const int mod = 998244353;

struct Mat {
  int n, m;
  vector<vector<int>> a;
  Mat() { }
  Mat(int _n, int _m) {n = _n; m = _m; a.assign(n, vector<int>(m, 0)); }
  Mat(vector< vector<int> > v) { n = v.size(); m = n ? v[0].size() : 0; a = v; }
  inline void make_unit() {
    assert(n == m);
    for (int i = 0; i < n; i++)  {
      for (int j = 0; j < n; j++) a[i][j] = i == j;
    }
  }
  inline Mat operator + (const Mat &b) {
    assert(n == b.n && m == b.m);
    Mat ans = Mat(n, m);
    for(int i = 0; i < n; i++) {
      for(int j = 0; j < m; j++) {
        ans.a[i][j] = (a[i][j] + b.a[i][j]) % mod;
      }
    }
    return ans;
  } 
  inline Mat operator - (const Mat &b) {
    assert(n == b.n && m == b.m);
    Mat ans = Mat(n, m);
    for(int i = 0; i < n; i++) {
      for(int j = 0; j < m; j++) {
        ans.a[i][j] = (a[i][j] - b.a[i][j] + mod) % mod;
      }
    }
    return ans;
  }
  inline Mat operator * (const Mat &b) {
    assert(m == b.n);
    Mat ans = Mat(n, b.m);
    for(int i = 0; i < n; i++) {
      for(int j = 0; j < b.m; j++) {
        for(int k = 0; k < m; k++) {
          ans.a[i][j] = (ans.a[i][j] + 1LL * a[i][k] * b.a[k][j] % mod) % mod;
        }
      }
    }
    return ans;
  }
  inline Mat pow(long long k) {
    assert(n == m);
    Mat ans(n, n), t = a; ans.make_unit();
    while (k) {
      if (k & 1) ans = ans * t;
      t = t * t;
      k >>= 1;
    }
    return ans;
  }
  inline Mat& operator += (const Mat& b) { return *this = (*this) + b; }
  inline Mat& operator -= (const Mat& b) { return *this = (*this) - b; }
  inline Mat& operator *= (const Mat& b) { return *this = (*this) * b; }
  inline bool operator == (const Mat& b) { return a == b.a; }
  inline bool operator != (const Mat& b) { return a != b.a; }
};

int32_t main() {
  ios_base::sync_with_stdio(0);
  cin.tie(0);
  int n; long long k; cin >> n >> k;
  Mat a(n, n);
  for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
      cin >> a.a[i][j];
    }
  } 
  Mat ans = a.pow(k);
  for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
      cout << ans.a[i][j] << ' ';
    }
    cout << '\n';
  }
  return 0;
}

```