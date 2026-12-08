
# Logical Operators

Python 논리 연산자의 개념, 동작 원리 및 활용 방법을 정리합니다.

## 1. Definition (정의)

논리 연산자는 피연산자의 참과 거짓을 평가하여
논리적인 판단을 수행하는 연산자입니다.

## 2. Types (종류)

| Operator | Description |
| :--- | :--- |
| `and` | 논리곱 |
| `or` | 논리합 |
| `not` | 논리 부정 |

## 3. Boolean Evaluation (참과 거짓 평가)

Python에서는 Boolean 자료형이 아닌 값도
참 또는 거짓으로 평가할 수 있습니다.

### Truthy Values (참으로 평가되는 값)

- True
- 0이 아닌 숫자
- 비어 있지 않은 문자열
- 비어 있지 않은 리스트, 튜플, 딕셔너리, 집합

### Falsy Values (거짓으로 평가되는 값)

- False
- None
- 0
- 0.0
- ""
- []
- {}
- ()
- set()

## 4. OR Operator (논리합 연산자)

### Syntax (문법)

```python
result = a or b
```

### Mechanism (동작 원리)

첫 번째 피연산자 a를 평가합니다.

- a가 참으로 평가되면 a를 반환합니다.
- a가 거짓으로 평가되면 b를 평가하여 반환합니다.

Python의 or 연산자는 항상 Boolean 값을
반환하는 것이 아니라 피연산자 자체를 반환합니다.

### Examples (실습 예제)

```python
print(True or False)   # True
print(False or True)   # True
print(10 or 20)        # 10
print(0 or 20)         # 20
print(None or "-")     # -
print("" or "default") # default
```

## 5. Short-Circuit Evaluation (단락 평가)

첫 번째 피연산자만으로 결과가 결정되면
두 번째 피연산자를 평가하지 않는 방식입니다.

```python
def get_value():
    print("Function executed")
    return 100

result = 10 or get_value()

print(result)
# 10
```

첫 번째 피연산자 10이 참으로 평가되므로
get_value() 함수는 실행되지 않습니다.

## 6. Practical Example (실무 활용)

API 응답의 메시지가 비어 있는 경우
대체값을 적용할 수 있습니다.

```python
response = {
    "message": None
}

message = response.get("message") or "-"

print(message)
# -
```

## 7. Limitations (주의사항)

0과 False도 거짓으로 평가되므로
유효한 데이터가 대체될 수 있습니다.

```python
score = 0

result = score or 100

print(result)
# 100
```

None만 대체하려면 다음과 같이 작성합니다.

```python
result = score if score is not None else 100

print(result)
# 0
```

## 8. Review Questions (복습 질문)

- or는 항상 Boolean 값을 반환하는가?
- 첫 번째 값이 참이면 두 번째 값도 평가하는가?
- 0 or 100의 결과는 무엇인가?
- None과 0을 구분해야 하는 이유는 무엇인가?
- 단락 평가는 어떤 상황에서 활용할 수 있는가?

## 9. References (참고 자료)

- [Python Boolean Operations](https://docs.python.org/3/library/stdtypes.html#boolean-operations-and-or-not)
