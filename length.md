```python
def length(points):
    total = 0.0
    for index in range(1, len(points)):
        total += distance(points[index - 1], points[index])
    return total
```

distance가 두 점 사이의 거리를 계산한다면, length는 여러 점을 순서대로 이은 선의 전체 길이를 계산합니다.<br>
각 줄은 다음 역할을 합니다.<br>
- total = 0.0: 길이를 누적할 값을 준비합니다.<br>
- range(1, len(points)): 두 번째 점부터 마지막 점까지 순회합니다. Python에서는 첫 번째 점의 번호가 0입니다.<br>
- points[index - 1], points[index]: 이전 점과 현재 점을 가져옵니다.<br>
- distance(...): 두 점 사이 구간의 길이를 계산합니다.<br>
- total += ...: 해당 구간의 길이를 누적합니다.<br>
- return total: 전체 길이를 반환합니다.<br><br>
예를 들어 다음 입력은:<br>
``` python
length([(0, 0), (3, 4), (6, 4)])
```
첫 구간 5와 다음 구간 3을 더해 **8.0**을 반환합니다.<br>
직접 거리 공식을 다시 작성하지 않고 distance를 호출하는 이유는, 이미 검증한 기능을 재사용하고 각 함수의 책임을 나누기 위해서입니다.<br><br>
2. 시작점으로 자동으로 돌아오지는 않습니다<br>
열린 선도 입력할 수 있으므로, 마지막 점과 첫 점을 자동으로 연결하지 않았습니다.<br>

```
[[0,0],[3,0],[3,4]]
결과: 7

[[0,0],[3,0],[3,4],[0,0]]
결과: 12
```
<table>
  <tr>
    <td>
      <img width="330" alt="열린 선의 길이: 7" src="https://github.com/user-attachments/assets/5c25e386-0f9f-46c1-a4e5-62de3ebf3271" />
    </td>
    <td>
      <img width="330" alt="닫힌 선의 길이: 12" src="https://github.com/user-attachments/assets/b8a30397-249e-41bf-b302-f4614681e23c" />
    </td>
  </tr>
</table>

두 번째 입력은 마지막에 시작점을 다시 넣었기 때문에 돌아오는 구간까지 포함됩니다. 점이 없거나 하나뿐이면 연결할 구간이 없어 결과는 0입니다.<br>
현재 화면은 손으로 그리는 캔버스가 아니라 좌표 목록으로 함수를 검증하는 최소 화면입니다.