## Number frequency

``df.x.value_counts()``

## Bin frequency

```python
df = pd.DataFrame([10, 20, 30, 91], columns=['x'])
bins = np.arange(0, 101, 10)
counts, edges = np.histogram(df['x'], bins)
tbl_data = sorted(zip(edges, counts), reverse=True)
tbl_str = '\n'.join(['>= %d%%\t%d' % (x, y) for x, y in tbl_data])
```