# segment_distance

`segment_distance(point, start, end)`는 **점 하나에서 선분까지의 최단거리**를 계산하는 함수이다.

여기서 선분은 시작점과 끝점 사이의 유한한 선을 뜻한다. 선을 무한히 연장한 직선과는 다르다.

---

## 1. 이 함수가 필요한 이유

`distance`는 두 점 사이의 거리만 계산한다. 하지만 그림과 경로를 비교할 때는 **경로의 점이 그림의 선에서 얼마나 떨어져 있는지** 알아야 한다.

예를 들어 그림의 선분이 `(0, 0) → (6, 0)`이고, 비교할 점이 `(3, 4)`라고 가정한다.

- 시작점 `(0, 0)`까지의 거리: **5**
- 끝점 `(6, 0)`까지의 거리: **5**
- 선분 내부의 가장 가까운 위치 `(3, 0)`까지의 거리: **4**

끝점만 비교하면 실제보다 멀다고 판단하게 된다. 따라서 선분 전체에서 가장 가까운 위치를 찾아 거리를 계산해야 한다.

## 2. 입력과 출력

입력은 측정할 점과 선분의 시작점·끝점이며, 각각 `(x, y)` 형태이다.

```python
segment_distance(
    (3, 4),  # 거리 측정할 점: point
    (0, 0),  # 선분 시작점: start
    (6, 0),  # 선분 끝점: end
)
```

결과:

```text
4.0
```

측정할 점 `(3, 4)`에서 선분 위의 `(3, 0)`이 가장 가까우므로 거리는 `4`이다.

결과의 단위는 입력 좌표와 같다. 픽셀 좌표를 넣으면 결과도 픽셀이다.

## 3. 구현 코드

`geometry.py`에 구현한 함수이다. 기존 `distance` 함수와 `math` 모듈을 사용한다.

```python
def segment_distance(point, start, end):
    segment_length = distance(start, end)
    if segment_length == 0.0:
        return distance(point, start)
    if not math.isfinite(segment_length):
        raise ValueError("선분이 계산 가능한 범위를 넘었습니다.")

    direction_x = (end[0] - start[0]) / segment_length
    direction_y = (end[1] - start[1]) / segment_length
    along = ((point[0] - start[0]) * direction_x
             + (point[1] - start[1]) * direction_y)
    if not math.isfinite(along):
        raise ValueError("점의 위치가 계산 가능한 범위를 넘었습니다.")

    if along <= 0.0:
        closest = start
    elif along >= segment_length:
        closest = end
    else:
        closest = (start[0] + direction_x * along,
                   start[1] + direction_y * along)
    return distance(point, closest)
```

## 4. 코드의 계산 과정

### 4-1. 선분의 길이 계산

```python
segment_length = distance(start, end)
```

기존 `distance` 함수로 시작점과 끝점 사이의 거리를 계산한다.

시작점과 끝점이 같으면 선분의 길이가 `0`이다. 이 경우 선분은 점 하나가 되므로, 해당 점까지의 거리를 바로 반환한다.

```python
if segment_length == 0.0:
    return distance(point, start)
```

이 처리는 이후 계산에서 선분 길이 `0`으로 나누는 문제도 방지한다.

### 4-2. 선분의 방향 계산

```python
direction_x = (end[0] - start[0]) / segment_length
direction_y = (end[1] - start[1]) / segment_length
```

두 값은 선분 방향으로 길이 `1`만큼 이동할 때의 가로·세로 변화이다.

좌표 차이를 선분 길이로 나누어, 선분의 길이와 방향을 분리한다. 이렇게 얻은 방향을 **단위 방향 벡터**라고 한다.

기본 예제의 선분 `(0, 0) → (6, 0)`에서는 다음과 같다.

```text
direction_x = 1
direction_y = 0
```

즉, 오른쪽으로만 향하는 선분이다.

### 4-3. 점의 위치를 선분 방향으로 투영

```python
along = ((point[0] - start[0]) * direction_x
         + (point[1] - start[1]) * direction_y)
```

`along`은 측정할 점을 선분이 놓인 직선에 수직으로 내렸을 때, 시작점에서 그 위치까지의 방향 있는 거리이다.

이 계산을 **투영**이라고 한다. 기본 예제의 점 `(3, 4)`에서는 `along = 3`이다.

- 음수: 시작점보다 뒤쪽
- `0`부터 선분 길이 사이: 선분 내부
- 선분 길이보다 큼: 끝점보다 앞쪽

### 4-4. 선분에서 가장 가까운 위치 선택

```python
if along <= 0.0:
    closest = start
elif along >= segment_length:
    closest = end
else:
    closest = (start[0] + direction_x * along,
               start[1] + direction_y * along)
```

수직으로 내린 위치가 선분 바깥이면 해당 방향의 끝점을 사용한다. 선분 내부이면 시작점에서 선분 방향으로 `along`만큼 이동한 위치를 사용한다.

이 처리가 있어야 무한한 직선이 아닌 **시작점과 끝점 사이의 선분까지 거리**를 계산할 수 있다.

### 4-5. 최종 거리 반환

```python
return distance(point, closest)
```

측정할 점과 가장 가까운 위치 사이의 거리를 기존 `distance` 함수로 계산한다.

거리 공식을 다시 작성하지 않고, 이미 구현하고 검증한 함수를 재사용한다.

### 4-6. 계산 범위 검사

```python
math.isfinite(segment_length)
math.isfinite(along)
```

계산한 값이 유한한 숫자인지 확인한다. 지나치게 큰 좌표 등으로 계산 결과가 무한대나 `NaN`이 된 경우 오류를 발생시킨다.

## 5. 테스트 예제

### 선분 내부로 수직으로 내리는 경우

```python
segment_distance((3, 4), (0, 0), (6, 0))
# 결과: 4.0
```

선분 위의 `(3, 0)`이 가장 가깝다.

### 같은 직선 위지만 선분 바깥인 경우

```python
segment_distance((9, 0), (0, 0), (6, 0))
# 결과: 3.0
```

점은 선분을 연장한 직선 위에 있지만, 선분 자체에는 포함되지 않는다. 따라서 끝점 `(6, 0)`까지의 거리를 반환한다.

### 점이 선분 위에 있는 경우

```python
segment_distance((3, 0), (0, 0), (6, 0))
# 결과: 0.0
```

점이 선분 위에 있으므로 거리는 `0`이다.

### 시작점과 끝점이 같은 경우

```python
segment_distance((3, 4), (0, 0), (0, 0))
# 결과: 5.0
```

선분이 점 하나이므로 `(3, 4)`와 `(0, 0)` 사이 거리를 반환한다.

## 6. 로컬 테스트 화면과 연결

기존 로컬 화면에 측정할 점·시작점·끝점 입력 칸과 계산 버튼을 추가했다.

버튼을 누르면 다음 순서로 동작한다.

1. 브라우저가 입력 좌표를 `/api/segment-distance`로 전송한다.
2. 서버가 좌표의 형태와 숫자 여부를 확인한다.
3. Python의 `segment_distance` 함수를 호출한다.
4. 계산 결과를 브라우저로 반환한다.
5. 브라우저가 반환된 거리를 표시한다.

브라우저에서 같은 공식을 다시 계산하지 않으므로, 실제 Python 함수의 동작을 확인할 수 있다.

이번 단계에서는 기존 기능을 포함한 자동 테스트 **35개가 모두 통과**했다.

## 7. 앞으로의 활용과 주의사항

그림은 여러 점을 순서대로 이은 선이며, 이웃한 두 점마다 하나의 선분을 구성한다.

앞으로 이 함수를 그림의 여러 선분에 적용하면, 경로의 점이 그림의 선 전체에서 얼마나 떨어져 있는지 측정할 수 있다.

다만 다음 사항을 구분해야 한다.

- 현재 함수는 **점 하나와 선분 하나 사이 거리**만 계산한다.
- 그림 전체의 유사도나 경로 생성은 별도의 기능이 필요하다.
- 가까운 거리만으로 선의 진행 순서나 전체 모양이 같다고 판단할 수는 없다.
- 평면 좌표용 함수이므로 위도·경도를 그대로 넣은 결과를 미터 거리로 해석하면 안 된다.

정리하면, `segment_distance`는 **실제 경로가 사용자가 그린 선에서 얼마나 벗어났는지 측정하기 위한 기본 함수**이다.