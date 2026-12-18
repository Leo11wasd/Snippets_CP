# DSU 

## Complexity

- Time:
- Memory:

## Notes

-

## Code

```cpp
struct Change
{
    ll a, b;
    bool rank_increased;
};

stack<Change> history;

ll find_set(int v, vector<ll> &parent)
{
    if (v == parent[v])
        return v;

    return find_set(parent[v], parent);
}

void make_set(int v, vector<ll> &parent, vector<ll> &ranks)
{
    if (parent[v] == -1)
    {
        parent[v] = v;
        ranks[v] = 0;
    }
}

void union_sets(int a, int b, vector<ll> &parent, vector<ll> &ranks)
{
    a = find_set(a, parent);
    b = find_set(b, parent);

    if (a == b)
    {
        history.push({-1, -1, false});
        return;
    }

    if (ranks[a] < ranks[b])
        swap(a, b);

    bool rank_increased = (ranks[a] == ranks[b]);

    history.push({a, b, rank_increased});

    parent[b] = a;

    if (rank_increased)
        ranks[a]++;
}

void rollback(vector<ll> &parent, vector<ll> &ranks)
{
    if (history.empty())
        return;

    auto [a, b, rank_increased] = history.top();
    history.pop();

    if (a == -1)
        return;

    parent[b] = b;

    if (rank_increased)
        ranks[a]--;
}
```