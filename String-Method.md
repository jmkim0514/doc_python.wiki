# String 관련 함수

## Ture로 평가되는 값
- bool(1)           # True
- bool(-1)          # True
- bool(0.1)         # True
- bool("Hello")     # True (비어있지 않은 문자열)
- bool([1, 2, 3])   # True (비어있지 않은 리스트)
- bool({"a": 1})    # True (비어있지 않은 딕셔너리)
- bool((1, 2))      # True (비어있지 않은 튜플)

## False로 평가되는 값
- bool(None)        # False
- bool(False)       # False
- bool(0)           # False
- bool(0.0)         # False
- bool('')          # False (빈 문자열)
- bool([])          # False (빈 리스트)
- bool({})          # False (빈 딕셔너리)
- bool(())          # False (빈 튜플)
- bool(set())       # False (빈 집합)
- bool(range(0))    # False (빈 range)

## eval
```python
eval(expression, globals=None, locals=None)
```
- expression: 실행하고자 하는 문자열 형태의 Python 표현식입니다.
- globals: 전역 변수를 담고 있는 딕셔너리입니다. 이 매개변수를 제공하지 않으면, 현재 전역 변수가 사용됩니다.
- locals: 지역 변수를 담고 있는 딕셔너리입니다. 이 매개변수를 제공하지 않으면, 현재 지역 변수가 사용됩니다.

```python
eval(expression, {'__builtins__': None}, {})
```
- 이 예에서는 내장 함수와 변수에 대한 접근을 차단하여 eval의 안전성을 높입니다.
- 사용자 입력을 직접 eval에 전달하지 말것
- ast.literal_eval은 eval보다 더 안전한 대안으로, Python의 리터럴을 안전하게 평가할 수 있음

```python
param = {'WIDTH': 128, "OFFSET": 32}
width = "(32 * WIDTH) * 2 - OFFSET"
eval(width, {'__builtins__': None}, params)
```
- globals와 locals 매개변수를 사용하여 실행 환경을 제한하고, 실행할 수 있는 코드를 엄격히 제한


## multi-startswith 설정

``` python
if string.startswith(("@", "+"))
```

## 여러개 문자가 있는지 확인할 때

```python
if any(word in data for word in [':', '+', '@']):
    print('hit')
```

## True or False
- 0은 False 이외의 숫자는 True 인식
```python
a = 0
if a: print('true')
else: print('false')
>> false

a = 1
if a: print('true')
else: print('false')
>> true
```

## 공백 제거
```python
string.replace(' ', '')
```

### 공백 확인
- isspace 는 space, \n, \r, \t 를 True로 인식한다.
- not 은 공백, None을 True로 인식한다.
- isspace는 None 처리시 Error가 발생한다.

```python
string.isspace()

tests = ['foo', ' ', '\r\n\t', '']
[s.isspace() for s in tests]
>>> [False, True, True, False]

tests = ['foo', ' ', '\r\n\t', '', None]
[not s for s in tests]
>>> [False, False, False, True, True]

tests = ['foo', ' ', '\r\n\t', '', None]
[not s or s.isspace() for s in tests]
>>> [False, True, True, True, True]
```
split
```python
string.split()            # 공백, \t, \n, \r 모두 제거

s = "a b c d"
s.split(maxsplit=2)  # max 3로 분리 - 콤마가 2개
>>> [a, b, c d]
s.split(maxsplit=4)  # max 5로 분리 - 콤마가 최대 4개
>>> [a, b, c, d]

```


# String Function

### 문자열 Check
 **Method** | **Description** |
--------|--------|
isalnum()     | 숫자와 문자일 때
isalpha()     | 문자만 일 때 (숫자나 기호가 아닐때)
isdecimal()   | 십진수 숫자일 때
isdigit()     | 숫자만 일때
isidentifier()| 식별자로 사용할 수 있는 문자열일 때
islower()     | 모두 소문자일 때
isnumeric()   | 수를 나타내는 문자열일 때, 한자 숫자 등도 포함
isprintable() | 프린트 가능한 문자열일 때
ispace()      | 스페이스, 탭 등 공백문자열 일때
istitle()     | 처음 문자만 대문자이고 나머지는 소문자일때
isupper()     | 모두 대문자일 때

### 문자열 변환
 **Method** | **Description** |
--------|--------|
upper()      | 모두 대문자로
lower()      | 모두 소문자로
swapcase()   | 대문자->소문자, 소문자->대문자
capitalize() | 첫 글자만 대문자 나머지는 소문자로
title()      | 단어마다 capitalize()
replace(old, new[, count]) | old 문자를 new 문자로, count 개수만큼

### 문자열 검색
- 아래 method 는 모두 문자열의 시작 위치(start)와 마지막(end) 위치를 설정할 수 있다.
- start만 설정 가능하다.

 **Method** | **Description**
--------|--------|
count (str[, start[, end]]) | 문자(str) 검색하여 개수 return
find (str[, start[, end]])  | str의 최초 위치 return, 없을 경우 -1 return, 왼쪽부터 검색
rfind (str[, start[, end]]) | str의 최초 위치 return, 없을 경우 -1 return, 오른쪽부터 검색
index (str[, start[, end]]) | str의 최초 위치 return 없을 경우 Error, 왼쪽부터 검색
rindex (str[, start[, end]]) | str의 최초 위치 return 없을 경우 Error, 오른쪽부터 검색
startswith (str[, start[, end]]) | 시작 문자열이 str 인지, 맞으면 True
endswith (str[, start[, end]]) | 끝나는 문자열이 str 인지?, 맞으면 True

- multiple startswith : 검색 문자열을 multiple로 사용하고 싶을 때
```python
string.startswith(('alp_clk_mux', 'alp_clk_mx', 'alp_clk_div'))
```


### 문자열의 공백/탭 삭제
 **Method** | **Description** |
--------|--------|
strip()  | 문자열 양쪽 공백 삭제
rstrip() | 문자열의 오른쪽 공백 삭제
lstrip() | 문자열의 왼쪽 공백 삭제


### 기타
 **Method** | **Description** |
--------|--------|
split (sep=None, maxsplit=-1)  | 문자열을 분할한다. 기본으로는 공백 문자로 분활한다. <br>sep 설정이 없는 경우 white-space 기준으로 문자열을 나눈다.<br>white-space는 공백,\t,\n 을 의미한다.
join (iterable) | 인수로 지정된 여러 문자열을 결합한다.
encode(endoding="utf-8", errors="strict") | 문자열을 지정한 인코딩 형식으로 변환

Example - split)
```python
s = "a b c  d"
s.split()
>>> ['a', 'b', 'c', 'd']
s.split(" ")
>>> ['a', 'b', 'c', '', 'd']
s.split(maxsplit=1)
>>> ['a', 'b c  d']
```

Example - join)
```python
>>> words = ['a', 'b', 'c']
>>> "-".join(words)
"a-b-c"
```

### 문자열 정렬하기
 **Method** | **Description** |
--------|--------|
center (len, fillchar) | 너비(len)를 지정하고 문자를 가운데 정렬한다.
ljust (len, fillchar)  | 너비(len)를 지정하고 문자를 왼쪽 정렬한다. 
rjust (len, fillchar)  |  너비(len)를 지정하고 문자를 오른쪽 정렬한다.
zfill (len, fillchar)  |  너비(len)를 지정하고 문자를 왼쪽 정렬한다.

examples)
```python
>>> word = " hi "
>>> word.center(12, "-")
---- hi ----
>>> word.ljust(12, "-")
 hi --------
>>> word.rjust(12, "-")
-------- hi
```