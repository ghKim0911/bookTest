# Vector, Embedding, 유사도

### Vector?

> AI에서 Vector라는 말은 가장 기본이 되는 개념
>
> 수학적 Vector의 정의와 대응되는 개념

### 수학적 의미의 Vector?

> 크기(길이)와 방향을 가진 수학적  개념&#x20;

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

위을 그림을 보게 되면 (0,0)에서 (3,2)로 뻗어가는 화살표를 볼 수 있음

저 화살표는 (0,0)에서 (3,2)로 가는 방향을 가지고 있음

또한 (0,0)에서 (3,2)사이의 거리, 즉 크기(길이)를 가지고 있음

그러므로 저 화살표를 **벡터**라고 함

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

위 그림처럼 시작점이 다 달라도 길이와 방향이 같다면 같은 벡터임

### AI 세계에서도 유사한 값을 찾는데 이런 개념이 쓰임!

남자 → 여자의 관계는\
왕 → 여왕의 관계와 비슷

Q. 남자의 데이터가 (-1, -3),여자의 데이터가 (0, -1), 왕의 데이터가 (2, -2)에 있을 때 여왕의 데이터는 어느 좌표에 있을 것인가?

A. (3, 0)

| 단어 | 벡터 값     |
| -- | -------- |
| 남자 | (-1, -3) |
| 여자 | (0, -1)  |
| 왕  | (2, -2)  |

여자 - 남자 = (0, -1) - (-1, -3) = (1, 2)

여왕 - 왕 = (a, b) - (2, -2) = (1, 2)

a = 3, b =0

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

이러한 방식을 통해 AI는 유사한 값을 찾음

다만 AI가 찾는 좌표는 2차원이나 3차원이 아니라,\
100차원이 넘는 공간에서 사용

### 저렇게 좌표에다가 단어의 값을 저장시키는 걸 임베딩(Embedding)이라고 한다!

### 그럼 유사도는?

> 임베딩 된 값 기준으로 비슷한! 유사한 값을 찾는 것!

### 유사도 예시 (빨간 원 안의 데이터들이 가까운 것)

#### 유클리드 유사도 : 거리로 비슷한 걸 찾는 것

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

#### 코사인 유사도 : 각도(방향)이 같은 것을 찾는 것

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>
