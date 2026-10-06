# distance

입력은 두 점의 좌표이며, 각 점은 (x, y) 형태입니다.
``` python
distance((0, 0), (3, 4))
```
결과: 5.0
<img width="737" height="30" alt="image" src="https://github.com/user-attachments/assets/b330d7b3-c3fd-499a-b2b0-36ff90df0bd8" />

가로로 3, 세로로 4만큼 떨어진 두 점의 직선거리는 피타고라스 공식에 따라 5


***

현재 코드는 다음과 같습니다.
```python
import math

def distance(a, b):
    delta_x = b[0] - a[0]
    delta_y = b[1] - a[1]
    return math.hypot(delta_x, delta_y)
```
1. delta_x는 두 점의 가로 방향 차이를 계산합니다.<br>
2. delta_y는 두 점의 세로 방향 차이를 계산합니다.<br>
3. math.hypot은 √(delta_x² + delta_y²)를 계산합니다.<br>
4. return으로 거리 값을 돌려주어 다른 함수가 사용할 수 있게 합니다.<br>
math는 Python 기본 라이브러리이므로 별도 설치가 필요하지 않습니다.<br>
결과를 함수 안에서 출력하지 않고 반환하는 이유는, 이후 다른 기능에서 이 값을 더하거나 비교해야 하기 때문입니다.<br>