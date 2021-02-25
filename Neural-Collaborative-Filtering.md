### Abstract & Introduction
* 기존 Linear Matrix Factorization 의 한계점을 지적한다.
* Neural Net 기반의 collaborative Filtering으로 non-linear 한 부분을 커버할수 있다.
* user와 item 관계를 보다 복잡하게 모델링 할 수 있다.


![](https://user-images.githubusercontent.com/3907357/109166024-95c35f00-77bf-11eb-9ccd-92523eafc741.png)

![](https://user-images.githubusercontent.com/3907357/109166721-5b0df680-77c0-11eb-95b5-1904f96a2c3e.png)
***
point-wise : 리그레션 과 같다 실제값과 예측값의 최소가 되는 시점을 찾아가는 과정
pair-wise : 1과 0 차이를 벌린다.
***
![](https://user-images.githubusercontent.com/3907357/109167079-b9d37000-77c0-11eb-931a-225ea2b6cfc6.png)

***
matrix Factorization 에서 보면 새로 들어온 u4 는 u1 과 가장 가깝고 그다음 u3 그다음 u2 인데 이것을 latent space 에서 보면 p4 는 p3보다 p2 랑 더 가깝다. 
***

![](https://user-images.githubusercontent.com/3907357/109167784-775e6300-77c1-11eb-8cdd-4ab01563262a.png)

![](https://user-images.githubusercontent.com/3907357/109168037-c60bfd00-77c1-11eb-905c-642d0ad3946b.png)
***
확률값을 찾을 때 binary cross entropy 을 사용함
label 이 binary 이기 때문에 즉 0 또는 1이기 때문에 0 아니면 1로 가야한다.
***

![](https://user-images.githubusercontent.com/3907357/109170373-0ff5e280-77c4-11eb-9cba-871831852c60.png)

![](https://user-images.githubusercontent.com/3907357/109170521-33b92880-77c4-11eb-9200-ca15644d6fe1.png)

![](https://user-images.githubusercontent.com/3907357/109170598-4895bc00-77c4-11eb-8588-a6ff4cd52b4d.png)

![](https://user-images.githubusercontent.com/3907357/109170713-5ea37c80-77c4-11eb-81c2-998c8721655d.png)

![](https://user-images.githubusercontent.com/3907357/109170804-77139700-77c4-11eb-8a46-b22787080096.png)
