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

### rating predictions
```
for userId, group in userId_grouped:
  if idx < 1:
    print(userId)
    # user가 rating한 movieId * 전체 movieId
    user_sim = item_cossim_df.loc[group['movieId']] # (n, 8938)
    print(user_sim)
    # user가 rating한 movieId * 1
    user_rating = group['rating'] # (n, 1)
    print(user_rating)
    # 전체 movieId * 1
    sim_sum = user_sim.sum(axis=0) # (8938, 1)
    print(sim_sum)

    # userId의 전체 rating predictions 
    pred_ratings = np.matmul(user_sim.T.to_numpy(), user_rating) / (sim_sum+1) # (8938 * 1)
    print(pred_ratings)
    item_prediction_result_df.loc[userId] = pred_ratings
  idx += 1
```
