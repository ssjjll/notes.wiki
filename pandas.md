### plots, move legend to right
```python
f = plt.figure()
df.plot(ax=f.gca())
plt.legend(loc='center left', bbox_to_anchar=(1.0, 0.5))
plt.show()
```

### how to plot top list
1. aggregate top list across time:
```python
df1 = df.groupby(["dt","name"])["f1"].count().rename("f1count").reset_index()
toplist = pd.unique( df1.sort_values("f1count").groupby("dt").tail(5)["name"] )
```

### how to generate stats table percentiles, min, max, etc
```python
df.groupby([by1, by2])[metrics].apply(lambda x:   
  x.describe(percentile=[0.1,0.5,0.9])
   .loc[["min","10%","50%","90%","max","count"]]
   .unstack()
)
```

