## Factorization Machines
![](https://user-images.githubusercontent.com/3907357/111724783-37167000-88a9-11eb-9a8c-3e770d0bd44d.png)
***
SVM (Support Vector Machine): [svm 참조 링크](http://hleecaster.com/ml-svm-concept/)
Real valued Feature Vector (실수를 이용한)
Factorization Machine 의 식은 linear time 이다. 즉 계산 복잡도가 심하지 않다 리니어 하다.

***
![](https://user-images.githubusercontent.com/3907357/111724831-4f868a80-88a9-11eb-990f-069f9648f04f.png)

***
Factorization Machine 장점
1. Sparse data
2. Linear Complexity
3. General Predictor 로서 추천시스템 이외 다른 머신러닝에서 사용할수 있다.
***
![](https://user-images.githubusercontent.com/3907357/111725615-b8bacd80-88aa-11eb-8e45-b08f26af9d20.png)
![](https://user-images.githubusercontent.com/3907357/111725662-d0925180-88aa-11eb-8610-e0dec9d3f13b.png)

***
이매트릭스는 Feature vector 을 만들때 user movie 데이터 뿐만아니라 다른 데이터들을 같이 합해서 만들었다. 
매트릭스를 보면 svm 머신 과 비슷 하다 왜냐면 svm 학습시킬때는 각각을 다 feature engineering 을 해주고 여러가지 feature column 등에 맞는 숫자를 넣고 그숫자를 자기고 하나의 feature 로 계산한다음 이것이 5에 속하는지 3에 속하는지 classification 문제로 풀수 있다.따러서 이것을 그대로 svm 에 넣어도 할수 있다 . 하지만 성능 차이는 분명이 존재하고 Factorization machine 이 속도가 빠르다.
***
![](https://user-images.githubusercontent.com/3907357/111727461-464bec80-88ae-11eb-9ff2-97766715ed54.png)

***
위내용은 Factorization Machines 이 General Predictor 하다는것을 나타냄
***

![](https://user-images.githubusercontent.com/3907357/111727380-23213d00-88ae-11eb-9007-6d9b17913667.png)

