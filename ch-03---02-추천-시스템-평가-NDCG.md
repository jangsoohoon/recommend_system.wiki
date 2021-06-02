![](https://user-images.githubusercontent.com/3907357/102957913-04b1dc80-451f-11eb-8994-cdaf79f062fc.png)

![](https://user-images.githubusercontent.com/3907357/102958167-aafde200-451f-11eb-8c4e-38ca6025b9dc.png)
***
DCG 에서 log 를 사용한 이유는 1등 에서 2등 맞춘 가중치와 2등에서 3등 맞춘 가중치에서 전자의 가중치를 더 주기 위함
***

![](https://user-images.githubusercontent.com/3907357/102958959-87d43200-4521-11eb-884a-9a5b761e10ff.png)
***
> CG 
> > 상위 아이템 p 개 => p 가 5이면 상위아이템 5개.

> > rel ==> relation 

> > 상위 아이템 p개에 대해 동일한 비중으로 합함 ==> 상위아이템 5개가 11010 이라했을경우 순서에 상관없이 합한 값을 의미

> DCG
> > 개별아이템에 대해 log 을 씌어 log normalization 을 적용함으로써 개별아이템의 위치가 올바른지 판단 예를 들어 1번다음에 오는 2번 아이템의 위치가 올바른지

> 
***

![](https://user-images.githubusercontent.com/3907357/102959116-ffa25c80-4521-11eb-9065-104bdeabb660.png)

![](https://user-images.githubusercontent.com/3907357/102959283-658ee400-4522-11eb-8465-65c011b43ada.png)
[https://towardsdatascience.com/confusion-matrix-for-your-multi-class-machine-learning-model-ff9aa3bf7826](https://towardsdatascience.com/confusion-matrix-for-your-multi-class-machine-learning-model-ff9aa3bf7826)

[NDCG](https://ride-or-die.info/normalized-discounted-cumulative-gain/)
