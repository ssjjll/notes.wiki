## how to generate stats table
### percentiles, min, max, etc
```python
df.groupby([by1, by2])[metrics].apply(lambda x:   
  x.describe(percentile=[0.1,0.5,0.9])
   .loc[["min","10%","50%","90%","max","count"]]
   .unstack()
)
```