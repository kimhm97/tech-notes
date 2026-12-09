
# Logical Operators

Python 논리 연산자의 개념, 동작 원리, 피연산자 반환 규칙,
단락 평가 및 실무 활용 방법을 정리합니다.

## Contents

1. [Definition](#1-definition)
2. [Types](#2-types)
3. [Truth Table](#3-truth-table)
4. [Truth Value Testing](#4-truth-value-testing)
5. [OR Operator](#5-or-operator)
6. [AND Operator](#6-and-operator)
7. [NOT Operator](#7-not-operator)
8. [Short-Circuit Evaluation](#8-short-circuit-evaluation)
9. [Operator Precedence](#9-operator-precedence)
10. [Practical Examples](#10-practical-examples)
11. [Limitations](#11-limitations)
12. [Best Practices](#12-best-practices)
13. [Review Questions](#13-review-questions)
14. [Terminology](#14-terminology)
15. [References](#15-references)

---

## 1. Definition

### 정의

논리 연산자(Logical Operator)는 피연산자의 참과 거짓을
평가하여 논리적인 판단을 수행하는 연산자입니다.

Python에서는 논리 연산자를 조건 판단뿐만 아니라
데이터 선택 및 함수 실행 제어에도 활용할 수 있습니다.

### Operator and Operand

| 용어 | 의미 | 설명 |
| :--- | :--- | :--- |
| Operator | 연산자 | 연산을 수행하는 기호 또는 키워드입니다. |
| Operand | 피연산자 | 연산의 대상이 되는 값이나 표현식입니다. |
| Operation | 연산 | 연산자가 수행하는 계산 또는 평가입니다. |

```python
10 or 20
```

- `10`: 첫 번째 피연산자
- `or`: 논리 연산자
- `20`: 두 번째 피연산자

---

## 2. Types

### 논리 연산자의 종류

| Operator | Description | Purpose |
| :--- | :--- | :--- |
| `and` | 논리곱 | 모든 조건을 충족해야 하는 경우 |
| `or` | 논리합 | 하나 이상의 조건을 충족하면 되는 경우 |
| `not` | 논리 부정 | 참과 거짓을 반전해야 하는 경우 |

Python의 `and`, `or`, `not`은 논리 연산을 수행하는
예약어(Keyword)입니다.

---

## 3. Truth Table

### 진리표

진리표(Truth Table)는 입력값에 따른 논리 연산의
결과를 정리한 표입니다.

### AND and OR

| A | B | A and B | A or B |
| :---: | :---: | :---: | :---: |
| False | False | False | False |
| False | True | False | True |
| True | False | False | True |
| True | True | True | True |

### NOT

| A | not A |
| :---: | :---: |
| True | False |
| False | True |

위 진리표는 피연산자가 Boolean 자료형인 경우입니다.

Python의 `and`와 `or`는 Boolean 자료형 이외의
피연산자도 처리하며, 피연산자 자체를 반환합니다.

---

## 4. Truth Value Testing

### 참·거짓 평가

Python에서는 Boolean 자료형이 아닌 객체도
참 또는 거짓으로 평가할 수 있습니다.

Boolean 자료형과 참·거짓 평가는 서로 다른 개념입니다.

- Boolean: True와 False를 나타내는 자료형입니다.
- Truth Value Testing: 객체를 참 또는 거짓으로 평가하는 과정입니다.

```python
number = 10

print(type(number))
# <class 'int'>

print(bool(number))
# True
```

정수 10은 int 자료형이지만 참으로 평가됩니다.

참으로 평가된다는 것이 원본 자료형이 bool로
변경된다는 의미는 아닙니다.

### 4.1. Truthy Values

참으로 평가되는 값을 의미합니다.

| Value | Type | Evaluation |
| :--- | :--- | :--- |
| `True` | bool | True |
| `10` | int | True |
| `-10` | int | True |
| `3.14` | float | True |
| `"hello"` | str | True |
| `"False"` | str | True |
| `"0"` | str | True |
| `" "` | str | True |
| `[0]` | list | True |
| `(0,)` | tuple | True |
| `{"a": None}` | dict | True |
| `{0}` | set | True |

일반적인 내장 자료형에서는 다음 값들이 참으로 평가됩니다.

- True
- 0이 아닌 숫자
- 비어 있지 않은 문자열
- 비어 있지 않은 리스트
- 비어 있지 않은 튜플
- 비어 있지 않은 딕셔너리
- 비어 있지 않은 집합

### 4.2. Falsy Values

거짓으로 평가되는 값을 의미합니다.

| Value | Type | Evaluation |
| :--- | :--- | :--- |
| `False` | bool | False |
| `None` | NoneType | False |
| `0` | int | False |
| `0.0` | float | False |
| `""` | str | False |
| `[]` | list | False |
| `()` | tuple | False |
| `{}` | dict | False |
| `set()` | set | False |

위 표는 대표적인 거짓 평가 값을 정리한 것입니다.

### 4.3. Boolean and String

Boolean 값과 문자열의 참·거짓 평가는 다릅니다.

```python
print(bool(False))
# False

print(bool("False"))
# True

print(bool("Y"))
# True

print(bool("N"))
# True
```

Python은 문자열에 작성된 단어의 의미를 해석하여
참과 거짓을 판단하지 않습니다.

문자열이 비어 있지 않으면 참으로 평가합니다.

따라서 Y와 N으로 표현된 문자열 데이터를 처리할 때는
비교 연산자를 사용하여 값을 명시적으로 비교해야 합니다.

```python
is_customer_ip = "N"

print(is_customer_ip == "N")
# True

print(not is_customer_ip)
# False
```

### 4.4. Internal Mechanism

객체의 참·거짓 평가는 다음 특수 메서드를 기반으로
수행됩니다.

| Method | Description |
| :--- | :--- |
| `__bool__()` | 객체의 참·거짓 평가 결과를 정의합니다. |
| `__len__()` | 객체의 길이를 반환합니다. |

평가 순서는 다음과 같습니다.

1. `__bool__()`이 정의되어 있으면 해당 결과를 사용합니다.
2. `__bool__()`이 없고 `__len__()`이 정의되어 있으면 길이를 확인합니다.
3. 길이가 0이면 거짓으로 평가합니다.
4. 길이가 양수이면 참으로 평가합니다.
5. 두 메서드가 모두 없으면 기본적으로 참으로 평가합니다.

특수 메서드가 잘못된 값을 반환하거나 실행 중 예외가
발생하면 참·거짓 평가 과정에서 오류가 발생할 수 있습니다.

```python
data = []

print(len(data))
# 0

print(bool(data))
# False
```

---

## 5. OR Operator

### 논리합 연산자

하나 이상의 조건이 참이면 전체 논리 결과가
참으로 평가되는 연산자입니다.

### 5.1. Syntax

```python
result = a or b
```

### 5.2. Mechanism

1. 첫 번째 피연산자 a를 평가합니다.
2. a가 참으로 평가되면 a 자체를 반환합니다.
3. a가 거짓으로 평가되면 b를 평가하여 반환합니다.

| First Operand | Return Value |
| :--- | :--- |
| Truthy | a |
| Falsy | b |

Python의 or 연산자는 반드시 Boolean 값을 반환하는
것이 아니라 선택된 피연산자 자체를 반환합니다.

### 5.3. Examples

```python
print(True or False)
# True

print(False or True)
# True

print(10 or 20)
# 10

print(0 or 20)
# 20

print(None or "-")
# -

print("" or "default")
# default

print(0 or None)
# None
```

### 5.4. Multiple Operands

```python
result = None or "" or 100 or 200

print(result)
# 100
```

실행 과정은 다음과 같습니다.

1. None은 거짓으로 평가됩니다.
2. 빈 문자열은 거짓으로 평가됩니다.
3. 100은 참으로 평가됩니다.
4. 100을 반환하고 평가를 종료합니다.
5. 200은 평가하지 않습니다.

모든 피연산자가 거짓에 해당하면 마지막 피연산자가
반환됩니다.

```python
print(0 or None or False)
# False
```

마지막 피연산자에 도달하면 참·거짓을 별도로 검사하지
않고 해당 표현식의 평가 결과를 반환합니다.

### 5.5. Purpose

or 연산자는 주로 다음 상황에서 사용합니다.

- 하나 이상의 조건을 충족하는지 확인합니다.
- 값이 거짓으로 평가될 때 대체값을 설정합니다.
- 앞의 값이 거짓일 때 뒤의 표현식을 실행합니다.

---

## 6. AND Operator

### 논리곱 연산자

모든 조건이 참이어야 전체 논리 결과가
참으로 평가되는 연산자입니다.

### 6.1. Syntax

```python
result = a and b
```

### 6.2. Mechanism

1. 첫 번째 피연산자 a를 평가합니다.
2. a가 거짓으로 평가되면 a 자체를 반환합니다.
3. a가 참으로 평가되면 b를 평가하여 반환합니다.

| First Operand | Return Value |
| :--- | :--- |
| Truthy | b |
| Falsy | a |

and 연산자는 거짓을 반환하기 위한 목적으로
사용하는 연산자가 아닙니다.

여러 조건을 모두 충족해야 하는 경우에 사용합니다.

첫 번째 거짓 값을 발견하는 순간 전체 논리곱의 결과가
거짓으로 결정되므로 뒤의 피연산자 평가를 생략합니다.

### 6.3. Examples

```python
print(10 and 20)
# 20

print(0 and 20)
# 0

print(10 and 0)
# 0

print(None and 100)
# None

print(True and "hello")
# hello

print(100 and False and 200)
# False
```

### 6.4. Multiple Operands

```python
result = 10 and 0 and 30

print(result)
# 0
```

실행 과정은 다음과 같습니다.

1. 10은 참으로 평가됩니다.
2. 0은 거짓으로 평가됩니다.
3. 0을 반환하고 평가를 종료합니다.
4. 30은 평가하지 않습니다.

앞의 모든 피연산자가 참으로 평가되면
마지막 피연산자를 평가하여 반환합니다.

```python
print(10 and 20 and 30)
# 30
```

### 6.5. Purpose

and 연산자는 주로 다음 상황에서 사용합니다.

- 여러 조건을 모두 충족하는지 확인합니다.
- 앞의 조건이 참일 때 뒤의 표현식을 실행합니다.
- 객체가 유효한 경우에만 후속 처리를 수행합니다.

---

## 7. NOT Operator

### 논리 부정 연산자

피연산자의 참·거짓 평가 결과를 반전하는 연산자입니다.

### 7.1. Syntax

```python
result = not a
```

### 7.2. Mechanism

| Operand | Return Value |
| :--- | :--- |
| Truthy | False |
| Falsy | True |

and와 or는 피연산자 자체를 반환하지만,
not은 항상 Boolean 값을 반환합니다.

### 7.3. Examples

```python
print(not True)
# False

print(not False)
# True

print(not 10)
# False

print(not 0)
# True

print(not None)
# True

print(not [])
# True

print(not "N")
# False
```

### 7.4. Practical Example

```python
ip_list = []

if not ip_list:
    print("조회할 IP가 없습니다.")
```

빈 리스트는 거짓으로 평가됩니다.

not 연산자는 해당 결과를 반전하므로
조건문의 결과가 참이 됩니다.

---

## 8. Short-Circuit Evaluation

### 단락 평가

전체 논리 연산의 결과가 확정되면 나머지
피연산자의 평가를 생략하는 방식입니다.

### 8.1. Why Short-Circuit Evaluation Works

and는 모든 조건이 참이어야 참이 됩니다.

따라서 하나의 조건이 거짓이면 나머지 조건과 관계없이
전체 논리 결과가 거짓으로 결정됩니다.

반대로 or는 하나 이상의 조건이 참이면 참이 됩니다.

따라서 하나의 조건이 참이면 나머지 조건과 관계없이
전체 논리 결과가 참으로 결정됩니다.

| Operator | Short-Circuit Condition |
| :--- | :--- |
| and | 거짓으로 평가되는 피연산자를 만났을 때 |
| or | 참으로 평가되는 피연산자를 만났을 때 |

단락 평가와 피연산자 자체를 반환하는 규칙은
구분해야 합니다.

단락 평가는 불필요한 평가를 생략하는 방식이며,
피연산자 반환은 Python 언어에서 정의한 반환 규칙입니다.

### 8.2. OR Short-Circuit Evaluation

```python
def get_value():
    print("Function executed")
    return 100


result = 10 or get_value()

print(result)
# 10
```

첫 번째 피연산자인 10이 참으로 평가되므로
get_value() 함수는 호출되지 않습니다.

### 8.3. AND Short-Circuit Evaluation

```python
def get_value():
    print("Function executed")
    return 100


result = 0 and get_value()

print(result)
# 0
```

첫 번째 피연산자인 0이 거짓으로 평가되므로
get_value() 함수는 호출되지 않습니다.

### 8.4. Function Execution

```python
result = 0 or get_value()

print(result)
# Function executed
# 100
```

```python
result = 10 and get_value()

print(result)
# Function executed
# 100
```

### 8.5. Error Prevention

단락 평가는 불필요한 연산을 생략할 뿐만 아니라
특정 오류를 방지하는 데에도 활용됩니다.

```python
response = None

if response is not None and response.get("ip"):
    print("IP가 존재합니다.")
```

response가 None이면 첫 번째 조건이 거짓이므로
response.get("ip")는 실행되지 않습니다.

따라서 None 객체에 get() 메서드를 호출할 때
발생하는 AttributeError를 방지할 수 있습니다.

단, 위 코드는 None 여부만 검증하므로
딕셔너리 이외의 자료형이 들어오는 경우에는
별도의 자료형 검증이 필요합니다.

```python
if isinstance(response, dict) and response.get("ip"):
    print("IP가 존재합니다.")
```

---

## 9. Operator Precedence

### 연산자 우선순위

논리 연산자 사이의 우선순위는 다음과 같습니다.

| Priority | Operator |
| :---: | :--- |
| 1 | not |
| 2 | and |
| 3 | or |

```python
result = True or False and False
```

위 표현식은 연산자 우선순위에 따라
다음과 같은 구조로 해석됩니다.

```python
result = True or (False and False)
```

최종 결과는 True입니다.

실제 실행 과정에서는 or의 단락 평가로 인해
오른쪽 표현식의 평가가 생략됩니다.

복잡한 조건식에서는 괄호를 사용하여 연산 순서와
개발 의도를 명확하게 표현하는 것이 좋습니다.

---

## 10. Practical Examples

### 실무 활용 예제

아래 예제는 논리 연산자의 활용 방법을 설명하기 위해
독립적으로 작성한 가상의 데이터 및 조건입니다.

### 10.1. Default Value Handling

값이 거짓으로 평가되는 경우 대체값을 설정합니다.

```python
response = {
    "message": None
}

message = response.get("message") or "-"

print(message)
# -
```

response.get("message")의 결과가 None이므로
or 오른쪽에 있는 대체값을 반환합니다.

### 10.2. Dictionary Key and Value

or 연산자는 키의 존재 여부를 확인하는 연산자가 아닙니다.

가져온 값의 참·거짓을 평가하는 연산자입니다.

키의 존재 여부를 확인하려면 in 연산자를 사용합니다.

```python
response = {
    "message": None
}

if "message" in response:
    print("키가 존재합니다.")
```

키가 존재하더라도 해당 값은 None일 수 있습니다.

### 10.3. get() and OR

dict.get()의 기본값과 or의 대체값은
서로 다른 기준으로 동작합니다.

```python
response.get("message", "-")
```

```python
response.get("message") or "-"
```

| Original Value | get(key, "-") | get(key) or "-" |
| :--- | :--- | :--- |
| Key does not exist | `"-"` | `"-"` |
| `None` | `None` | `"-"` |
| `""` | `""` | `"-"` |
| `0` | `0` | `"-"` |
| `False` | `False` | `"-"` |
| `"OK"` | `"OK"` | `"OK"` |

dict.get()의 기본값은 키가 존재하지 않을 때 적용됩니다.

or의 대체값은 가져온 값이 거짓으로 평가될 때 적용됩니다.

### 10.4. Multiple Conditions

여러 조건을 모두 만족하는 경우에만 처리합니다.

```python
enabled = True
score = 90
is_customer_ip = "N"

if enabled and score >= 80 and is_customer_ip == "N":
    print("조건 충족")
```

| Condition | Result |
| :--- | :--- |
| enabled | True |
| score >= 80 | True |
| is_customer_ip == "N" | True |

모든 조건이 참이므로 조건문 내부의 코드를 실행합니다.

### 10.5. String-based Condition

문자열 Y와 N은 모두 참으로 평가됩니다.

따라서 문자열의 의미를 판단하려면 비교 연산자를
사용해야 합니다.

```python
is_customer_ip = "N"

if is_customer_ip == "N":
    print("가맹점 IP가 아닙니다.")
```

비정상 입력값까지 고려하면 다음 조건식은
서로 다른 결과를 반환합니다.

```python
is_customer_ip == "N"
```

```python
is_customer_ip != "Y"
```

| Input | == "N" | != "Y" |
| :--- | :--- | :--- |
| `"Y"` | False | False |
| `"N"` | True | True |
| `None` | False | True |
| `""` | False | True |
| `"-"` | False | True |
| `"ERROR"` | False | True |

비가맹점이라는 사실이 확인된 경우에만 처리해야 한다면
명시적으로 N과 비교하는 방식이 적합합니다.

가맹점 여부가 확인되지 않은 데이터가 정상적인
비가맹점 데이터로 처리되는 문제를 방지할 수 있습니다.

### 10.6. Conditional Function Execution

and를 사용하여 함수 실행 여부를 제어할 수 있습니다.

```python
def send_message():
    print("메시지 전송")


enabled = False

enabled and send_message()
```

enabled가 거짓이므로 send_message() 함수는
실행되지 않습니다.

다만 실행 의도를 명확하게 표현하기 위해
다음과 같은 조건문 사용을 권장합니다.

```python
if enabled:
    send_message()
```

### 10.7. Conditional Evaluation and Assignment

논리 연산자를 조건문에서 사용하는 경우와
변수에 할당하는 경우를 구분해야 합니다.

```python
a = 10
b = 20
```

조건문에서 사용합니다.

```python
if a and b:
    print("조건 충족")
```

변수에 할당합니다.

```python
result = a and b

print(result)
# 20

print(type(result))
# <class 'int'>
```

Boolean 자료형으로 변환합니다.

```python
result = bool(a and b)

print(result)
# True

print(type(result))
# <class 'bool'>
```

| Expression | Purpose |
| :--- | :--- |
| `if a and b:` | 모든 조건의 충족 여부를 판단합니다. |
| `result = a and b` | 반환된 피연산자를 저장합니다. |
| `return a and b` | 반환된 피연산자를 함수의 결과로 전달합니다. |
| `bool(a and b)` | 최종 결과를 Boolean 값으로 변환합니다. |

---

## 11. Limitations

### 한계 및 주의사항

### 11.1. Valid Falsy Values

논리적으로 거짓으로 평가되는 값과
업무적으로 유효하지 않은 값은 서로 다른 개념입니다.

```python
score = 0

result = score or "-"

print(result)
# -
```

숫자 0은 정상적인 데이터일 수 있지만,
or 연산에서는 거짓으로 평가됩니다.

따라서 정상적인 값이 대체값으로 변경될 수 있습니다.

### 11.2. Handling None

None인 경우에만 대체값을 사용하려면
None 여부를 명시적으로 확인합니다.

```python
score = 0

result = score if score is not None else "-"

print(result)
# 0
```

위 문법은 조건부 표현식(Conditional Expression)입니다.

```python
value_if_true if condition else value_if_false
```

일반적인 조건문으로 표현하면 다음과 같습니다.

```python
if score is not None:
    result = score
else:
    result = "-"
```

| Original Value | score or "-" | Conditional Expression |
| :--- | :--- | :--- |
| `100` | `100` | `100` |
| `50` | `50` | `50` |
| `0` | `"-"` | `0` |
| `None` | `"-"` | `"-"` |
| `False` | `"-"` | `False` |
| `""` | `"-"` | `""` |

데이터 처리 요구사항에 따라 적절한 방식을
선택해야 합니다.

### 11.3. Return Type Consistency

and와 or는 피연산자 자체를 반환하므로
입력값에 따라 반환 자료형이 달라질 수 있습니다.

```python
result = response and response.get("ip")
```

| response | result |
| :--- | :--- |
| `None` | `None` |
| `{}` | `{}` |
| `False` | `False` |
| `{"ip": "192.0.2.1"}` | `"192.0.2.1"` |
| `{"status": "OK"}` | `None` |

반환 자료형이 일정하지 않으면 후속 데이터 처리에서
오류가 발생할 수 있습니다.

자료형을 검증하고 처리 조건을 명시적으로 작성하여
반환값의 범위를 제한할 수 있습니다.

```python
if isinstance(response, dict):
    ip = response.get("ip")
    result = ip if isinstance(ip, str) else None
else:
    result = None
```

위 코드는 결과를 문자열 또는 None으로 제한합니다.

단, 해당 문자열이 유효한 IP 주소인지는
별도의 검증이 필요합니다.

---

## 12. Best Practices

### 권장 사용 방법

| Purpose | Recommended Expression |
| :--- | :--- |
| 모든 조건 충족 여부 | `if a and b:` |
| 하나 이상의 조건 충족 여부 | `if a or b:` |
| 참·거짓 반전 | `if not a:` |
| 거짓으로 평가되는 값 대체 | `result = a or default` |
| 키 존재 여부 확인 | `if key in data:` |
| 키가 없을 때 기본값 적용 | `data.get(key, default)` |
| None만 대체 | `a if a is not None else b` |
| 조건에 따른 값 선택 | `a if condition else b` |
| Boolean 결과 반환 | `bool(a and b)` |

### Development Considerations

- 논리 연산자의 사용 목적을 먼저 파악합니다.
- 피연산자의 자료형과 실제 입력값을 확인합니다.
- 참·거짓 평가와 실제 반환값을 구분합니다.
- 정상적인 0과 False가 대체되지 않도록 주의합니다.
- 문자열 Y와 N은 명시적으로 비교합니다.
- 반환값의 자료형이 달라질 가능성을 확인합니다.
- 복잡한 조건식은 괄호를 사용하여 의도를 명확하게 표현합니다.
- 테스트 데이터뿐만 아니라 전체 요구사항을 기준으로 조건을 작성합니다.
- 코드의 길이보다 가독성과 유지보수성을 고려합니다.

### Summary

| Operator | Truthy First Operand | Falsy First Operand |
| :--- | :--- | :--- |
| `a or b` | a 반환 | b 평가 후 반환 |
| `a and b` | b 평가 후 반환 | a 반환 |
| `not a` | False 반환 | True 반환 |

and는 처음 만나는 거짓에 해당하는 피연산자를 반환하며,
앞의 피연산자가 모두 참이면 마지막 피연산자를 반환합니다.

or는 처음 만나는 참에 해당하는 피연산자를 반환하며,
앞의 피연산자가 모두 거짓이면 마지막 피연산자를 반환합니다.

두 연산자 모두 마지막 피연산자에 도달하면
해당 표현식의 평가 결과를 그대로 반환합니다.

---

## 13. Review Questions

### 13.1. Execution Results

다음 코드의 실행 결과를 예측합니다.

```python
print(10 and 20)
print(10 or 20)
print(10 and 0 and 30)
print(None or "" or 100)
print(not "N")
print(bool("False"))
```

<details>
<summary>Answer</summary>

```text
20
10
0
100
False
True
```

</details>

### 13.2. Multiple Operands

```python
print(100 and 200 and 0 and 400)
print(100 and 200 and 300)
print(None and 100)
print(100 and False and 200)
print(0 or None or 300)
print(100 or 200 or 300)
```

<details>
<summary>Answer</summary>

```text
0
300
None
False
300
100
```

</details>

### 13.3. Short-Circuit Evaluation

```python
def get_data():
    print("함수 실행")
    return 100


result = 0 and get_data()

print(result)
```

함수가 실행되는지 확인하고 최종 결과를 설명합니다.

<details>
<summary>Answer</summary>

첫 번째 피연산자인 0이 거짓으로 평가됩니다.

단락 평가에 의해 get_data() 함수는 호출되지 않으며,
첫 번째 피연산자인 0이 반환됩니다.

```text
0
```

</details>

### 13.4. Valid Data Handling

```python
response = {
    "score": 0
}

score = response.get("score") or "-"

print(score)
```

출력 결과와 데이터 처리 과정의 문제점을 설명합니다.

<details>
<summary>Answer</summary>

출력 결과는 "-"입니다.

정상적인 숫자 0이 거짓으로 평가되면서 대체값으로
변경되는 문제가 발생합니다.

```python
score = response.get("score")
score = score if score is not None else "-"
```

위와 같이 작성하면 정상적인 숫자 0을 보존할 수 있습니다.

</details>

### 13.5. Multiple Conditions

다음 요구사항을 모두 만족하는 조건문을 작성합니다.

- 자동 처리 기능이 활성화되어 있습니다.
- 점수가 70점 이상입니다.
- 가맹점 IP가 아닙니다.
- 국가 코드가 KR이 아닙니다.

```python
enabled = True
score = 85
is_customer_ip = "N"
country = "KR"
```

<details>
<summary>Answer</summary>

```python
if (
    enabled
    and score >= 70
    and is_customer_ip == "N"
    and country != "KR"
):
    print("조건 충족")
```

country가 KR이므로 마지막 조건은 거짓입니다.

따라서 조건문 내부의 코드는 실행되지 않습니다.

</details>

### 13.6. Return Value and Type

다음 두 표현식의 반환값과 자료형을 비교합니다.

```python
result = 10 and 20
```

```python
result = bool(10 and 20)
```

<details>
<summary>Answer</summary>

| Expression | Return Value | Type |
| :--- | :--- | :--- |
| `10 and 20` | 20 | int |
| `bool(10 and 20)` | True | bool |

첫 번째 표현식은 선택된 피연산자 자체를 반환합니다.

두 번째 표현식은 논리 연산으로 반환된 20을
Boolean 값으로 변환합니다.

</details>

### 13.7. Technical Interview

Python에서 and와 or는 왜 반드시 True 또는 False를
반환하지 않는지 설명합니다.

<details>
<summary>Answer</summary>

Python의 and와 or는 피연산자의 참·거짓을 평가하여
단락 평가를 수행하며, 선택된 피연산자 자체를
반환하도록 정의되어 있습니다.

따라서 조건 판단뿐만 아니라 데이터 선택 및
대체값 처리에도 활용할 수 있습니다.

참·거짓 평가와 반환값은 서로 구분되는 개념입니다.

</details>


---

## 14. References

### Python Official Documentation

- [Truth Value Testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)
- [Boolean Operations](https://docs.python.org/3/library/stdtypes.html#boolean-operations-and-or-not)
- [Boolean Operations - Language Reference](https://docs.python.org/3/reference/expressions.html#boolean-operations)
- [Operator Precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)
- [Mapping Types - dict](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)
- [Conditional Expressions](https://docs.python.org/3/reference/expressions.html#conditional-expressions)
- [Object.__bool__](https://docs.python.org/3/reference/datamodel.html#object.__bool__)
- [Object.__len__](https://docs.python.org/3/reference/datamodel.html#object.__len__)
- [Built-in Functions - bool](https://docs.python.org/3/library/functions.html#bool)
- [Built-in Functions - isinstance](https://docs.python.org/3/library/functions.html#isinstance)

### Documentation Reading Guide

공식 문서는 다음 순서로 확인합니다.

1. Truth Value Testing: 객체의 참·거짓 평가 기준
2. Boolean Operations: 논리 연산자의 반환 규칙
3. Boolean Operations - Language Reference: 논리 연산의 문법 및 동작
4. Operator Precedence: 연산자 우선순위
5. Mapping Types: dict.get()의 기본값 처리
6. Conditional Expressions: 조건부 표현식
7. Data Model: 객체의 내부 참·거짓 평가 방식
8. Built-in Functions: bool() 및 isinstance()의 기능

### Official Definition

Python 공식 문서에서는 논리 연산자의 반환 규칙을
다음과 같이 설명합니다.

| Operation | Result |
| :--- | :--- |
| `x or y` | if x is true, then x, else y |
| `x and y` | if x is false, then x, else y |
| `not x` | x의 참·거짓 평가 결과를 반전 |

or는 x가 참이면 x를 반환하고, 그렇지 않으면 y를 반환합니다.

and는 x가 거짓이면 x를 반환하고, 그렇지 않으면 y를 반환합니다.

not은 피연산자의 참·거짓 평가 결과를 반전하여
Boolean 값으로 반환합니다.

실제 개발 환경의 Python 버전에 맞는 공식 문서를
참고하는 것이 좋습니다.
