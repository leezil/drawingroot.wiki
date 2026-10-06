# resample

`resample(points, count)`는 **선을 따라 일정한 거리 간격으로 새로운 점을 배치하는 함수**이다.

원본 좌표 목록은 수정하지 않고 새 목록을 반환하며, 시작점과 끝점을 유지한다.

---

## 1. 이 함수가 필요한 이유

사용자가 그린 선은 기록 방식이나 그리는 속도에 따라 점의 간격이 불균일할 수 있다.

이 상태에서 점별 거리 오차를 평균 내면, 점이 많이 몰린 구간이 평가에 더 큰 영향을 준다.

`resample`은 선을 따라 점을 일정한 간격으로 다시 배치하여, 특정 구간의 점 개수가 평가에 과도한 영향을 주는 것을 줄이기 위한 함수이다.

기존 점을 몇 개 골라내는 것이 아니라, **선분 내부에도 새로운 좌표를 계산해서 배치한다.**

## 2. 입력과 출력

입력은 원본 선의 좌표 목록과 새로 배치할 점의 개수이다.

```python
resample(
    [(0, 0), (1, 0), (9, 0), (10, 0)],
    count=6,
)
```

결과 좌표:

```text
[(0,0), (2,0), (4,0), (6,0), (8,0), (10,0)]
```

원본 선의 전체 길이는 `10`이다.

점 6개 사이에는 구간이 5개 있으므로, 목표 간격은 다음과 같다.

```text
목표 간격 = 전체 길이 ÷ (점 개수 - 1)
          = 10 ÷ 5
          = 2
```

`count`에는 시작점과 끝점도 포함된다.

## 3. 구현 코드

`geometry.py`에 구현한 함수이다. 기존 `length`, `distance` 함수와 `math` 모듈을 사용한다.

```python
def resample(points, count):
    if type(count) is not int or count < 2:
        raise ValueError("새 점 개수는 2 이상의 정수여야 합니다.")
    if len(points) == 0:
        raise ValueError("재배치할 선의 좌표가 하나 이상 필요합니다.")

    total = length(points)
    if not math.isfinite(total):
        raise ValueError("선의 길이가 계산 가능한 범위를 넘었습니다.")
    if total == 0.0:
        return [tuple(points[0]) for _ in range(count)]

    sampled = [tuple(points[0])]
    segment_index = 1
    walked = 0.0
    segment_length = distance(points[0], points[1])

    for sample_index in range(1, count - 1):
        target = total * (sample_index / (count - 1))

        while segment_index < len(points) - 1 and (
            segment_length == 0.0 or walked + segment_length < target
        ):
            walked += segment_length
            segment_index += 1
            segment_length = distance(
                points[segment_index - 1],
                points[segment_index],
            )

        start, end = points[segment_index - 1], points[segment_index]
        ratio = 0.0 if segment_length == 0.0 else (
            target - walked
        ) / segment_length
        ratio = max(0.0, min(1.0, ratio))

        sampled.append((
            start[0] + (end[0] - start[0]) * ratio,
            start[1] + (end[1] - start[1]) * ratio,
        ))

    sampled.append(tuple(points[-1]))
    return sampled
```

## 4. 코드의 계산 과정

### 4-1. 입력 조건 확인

```python
if type(count) is not int or count < 2:
    raise ValueError("새 점 개수는 2 이상의 정수여야 합니다.")
```

시작점과 끝점을 포함해야 하므로 새 점 개수는 2 이상의 정수로 받는다.

문자열, 소수, `True` 등의 값은 점 개수로 사용하지 않는다.

```python
if len(points) == 0:
    raise ValueError("재배치할 선의 좌표가 하나 이상 필요합니다.")
```

원본 좌표가 비어 있으면 새 점을 배치할 대상이 없으므로 오류를 발생시킨다.

### 4-2. 전체 길이 계산

```python
total = length(points)
```

기존 `length` 함수를 사용해 원본 선의 전체 길이를 구한다.

`math.isfinite`로 계산 결과가 유한한 숫자인지도 확인한다.

```python
if total == 0.0:
    return [tuple(points[0]) for _ in range(count)]
```

점이 하나뿐이거나 모든 점이 같은 위치이면 전체 길이는 `0`이다.

이 경우 이동할 선이 없으므로 같은 좌표를 요청한 개수만큼 반환한다.

### 4-3. 시작점과 탐색 상태 준비

```python
sampled = [tuple(points[0])]
segment_index = 1
walked = 0.0
segment_length = distance(points[0], points[1])
```

각 변수의 역할은 다음과 같다.

- `sampled`: 새로 배치한 좌표 목록
- `segment_index`: 현재 확인하는 선분의 끝점 번호
- `walked`: 현재 선분에 도착하기 전에 지나온 누적 길이
- `segment_length`: 현재 선분의 길이

첫 좌표는 계산으로 다시 만들지 않고 그대로 복사해 시작점을 유지한다.

### 4-4. 중간 점의 목표 거리 계산

```python
for sample_index in range(1, count - 1):
    target = total * (sample_index / (count - 1))
```

시작점과 끝점을 제외한 중간 점들을 배치한다.

`target`은 시작점에서 원본 선을 따라 얼마나 이동한 위치에 새 점을 놓을지를 나타낸다.

길이 `10`의 선에 점 6개를 배치하는 기본 예제에서는 다음과 같다.

```text
중간 점의 목표 거리: 2, 4, 6, 8
시작점의 위치: 0
끝점의 위치: 10
```

### 4-5. 목표 위치가 들어 있는 선분 찾기

```python
while segment_index < len(points) - 1 and (
    segment_length == 0.0 or walked + segment_length < target
):
    walked += segment_length
    segment_index += 1
    segment_length = distance(
        points[segment_index - 1],
        points[segment_index],
    )
```

현재 선분의 끝까지 이동해도 목표 거리에 도달하지 못하면 다음 선분으로 넘어간다.

반복된 좌표로 만들어진 길이 `0`의 선분도 건너뛴다.

목표 위치는 순서대로 증가하므로, 매번 처음부터 찾지 않고 이전에 확인하던 선분에서 탐색을 이어간다.

### 4-6. 선분 내부에서 이동할 비율 계산

```python
ratio = 0.0 if segment_length == 0.0 else (
    target - walked
) / segment_length
```

`target - walked`는 현재 선분 안에서 추가로 이동해야 하는 거리이다.

이를 현재 선분 길이로 나누면 이동 비율을 얻는다.

- `ratio = 0`: 선분 시작점
- `ratio = 0.5`: 선분 중간
- `ratio = 1`: 선분 끝점

```python
ratio = max(0.0, min(1.0, ratio))
```

소수점 계산 오차로 비율이 선분 범위를 벗어나지 않도록 `0~1`로 제한한다.

### 4-7. 새 좌표 계산

```python
x = start[0] + (end[0] - start[0]) * ratio
y = start[1] + (end[1] - start[1]) * ratio
```

시작점에서 끝점 방향으로 `ratio`만큼 이동한 위치를 계산한다.

이처럼 두 좌표 사이의 중간 위치를 비율로 계산하는 것을 **선형 보간**이라고 한다.

### 4-8. 끝점 추가와 결과 반환

```python
sampled.append(tuple(points[-1]))
return sampled
```

마지막 좌표를 그대로 복사해 끝점을 유지한 뒤 새 목록을 반환한다.

원본 좌표 목록은 수정하지 않는다.

## 5. 테스트 예제

### 불균일한 직선

```python
resample([(0, 0), (1, 0), (9, 0), (10, 0)], 6)
```

결과 좌표:

```text
[(0,0), (2,0), (4,0), (6,0), (8,0), (10,0)]
```

원본 점 사이의 간격은 불균일하지만, 새 점은 거리 `2` 간격으로 배치된다.

### 꺾인 선

```python
resample([(0, 0), (3, 0), (3, 4)], 3)
```

결과 좌표:

```text
[(0,0), (3,0.5), (3,4)]
```

전체 길이가 `7`이므로 목표 간격은 `3.5`이다.

중간 점은 원본 선을 따라 오른쪽으로 `3`, 위쪽으로 `0.5` 이동한 위치이다.

시작점과 끝점을 바로 연결한 직선 위에 배치하는 것이 아니다.

### 점이 하나뿐인 경우

```python
resample([(3, 4)], 3)
```

결과:

```text
[(3,4), (3,4), (3,4)]
```

이동할 선이 없으므로 같은 좌표를 반복한다.

### 빈 좌표 목록

```python
resample([], 6)
# ValueError 발생
```

재배치할 대상이 없으므로 오류로 처리한다.

### 점 개수가 2인 경우

```python
resample([(0, 0), (3, 0), (3, 4)], 2)
```

결과:

```text
[(0,0), (3,4)]
```

시작점과 끝점만 반환하므로 중간 꼭짓점은 포함되지 않는다.

## 6. 로컬 테스트 화면과 연결

기존 로컬 화면에 원본 좌표 목록과 새 점 개수 입력 칸을 추가했다.

계산 버튼을 누르면 다음 순서로 동작한다.

1. 브라우저가 원본 좌표와 점 개수를 `/api/resample`로 전송한다.
2. 서버가 입력 좌표와 점 개수를 확인한다.
3. Python의 `resample` 함수를 호출한다.
4. 새 좌표 목록과 원본 선 기준 목표 간격을 반환한다.
5. 브라우저가 결과를 표시한다.

함수 자체는 2 이상의 정수 개수를 받지만, 로컬 API에서는 화면과 서버의 부담을 제한하기 위해 **최대 1,000개**로 제한한다.

이번 단계에서는 기존 기능을 포함한 자동 테스트 **72개가 모두 통과**했다.

## 7. 앞으로의 활용과 주의사항

재배치한 점들에 `polyline_distance`를 적용하면, 이후 선과 선 사이의 평균 거리 오차를 계산하는 기초로 활용할 수 있다.

다만 다음 사항을 구분해야 한다.

- 일정한 간격은 **원본 선을 따라 이동한 거리**를 기준으로 한다.
- 꺾이는 구간에서는 새 점 사이의 직선거리가 목표 간격보다 짧을 수 있다.
- 점을 너무 적게 배치하면 꼭짓점이 생략될 수 있다.
- 새 점들을 직선으로 다시 연결한 선은 원본과 모양·길이가 달라질 수 있다.
- 원본 좌표는 별도로 보관하고 재배치한 점은 비교용으로 사용하는 것이 중요하다.
- 마지막 점과 첫 점은 자동으로 연결하지 않는다.
- 닫힌 선은 원본 목록의 마지막에 시작점을 다시 넣어 표현한다. 반환 개수에는 반복된 끝점도 포함된다.
- 위도·경도를 그대로 넣어 미터 간격으로 해석하면 안 된다.

정리하면, `resample`은 **선의 길이를 기준으로 점을 일정한 간격에 배치하여, 이후 모양 비교를 위한 샘플을 만드는 기본 함수**이다.