### panda unstack (group and apply)
```
print(sparse_matrix)
print(train_df.groupby('movieId').apply(lambda x: pd.Series(x['rating'].values, index=x['userId'])))
sparse_matrix = train_df.groupby('movieId').apply(lambda x: pd.Series(x['rating'].values, index=x['userId'])).unstack()
sparse_matrix.index.name = 'movieId'

sparse_matrix.head(10)
```
#### referance
[group and apply](https://rfriend.tistory.com/383)

[unstack](https://pandas.pydata.org/pandas-docs/stable/user_guide/reshaping.html)
