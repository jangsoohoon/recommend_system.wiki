* RMSE (Root Mean Square Error)
![](https://user-images.githubusercontent.com/3907357/102778237-8f86c000-43d5-11eb-98a0-d04e00bd1389.png)


***
이것은 scale dependent 하다 예를 들어보면 두가지의 시스템이 있는데 하나는 점수를 0 ~ 10 까지의 점수를 측정하고 다른하나는 0 ~ 100 까지의 점수를 측정한다했을경우
같은 0.01 의 error 값을 얻었을경우 두가지 시스템이 같은 추천시스템 결과를 내고 있다고 보기 어렵다.
***

![](https://user-images.githubusercontent.com/3907357/102778622-45eaa500-43d6-11eb-92da-0aa0bff258f0.png)

***
오차를 제곱함으로서 오차를 더욱 부각하게 만들고 난후 root 을 사용하여 원래 scale 의 의미있는 숫자로 돌아간다.
***

![](https://user-images.githubusercontent.com/3907357/102779235-3ddf3500-43d7-11eb-9335-e30cf9ef3744.png)
***
model A 는 3.5 로 동일한 등급을 매겼고 RMSE 는 0.9186 이고 model B 는 다양한 점수를 예측하였고 RMSE 는 1.3463 이다.
RMSE 만 봤을꼉우 model A 가 더 좋은 model 이지만 결과를 봤을때는 그렇지가 않다. 따라서 좋은 모델을 판별할때는 RMSE 뿐만아니라 결과 예측값과 실측값또한 비교해봐야한다.
***
