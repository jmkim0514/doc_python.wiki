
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
--------|--------|--------|
count (str[, start[, end]]) | 문자(str) 검색하여 개수 return
find (str[, start[, end]])  | str의 최초 위치 return, 없을 경우 -1 return, 왼쪽부터 검색
rfind (str[, start[, end]]) | str의 최초 위치 return, 없을 경우 -1 return, 오른쪽부터 검색
index (str[, start[, end]]) | str의 최초 위치 return 없을 경우 Error, 왼쪽부터 검색
rindex (str[, start[, end]]) | str의 최초 위치 return 없을 경우 Error, 오른쪽부터 검색
startswith (str[, start[, end]]) | 시작 문자열이 str 인지, 맞으면 True
endswith (str[, start[, end]]) | 끝나는 문자열이 str 인지?, 맞으면 True


### 문자열의 공백/탭 삭제
 **Method** | **Description** |
--------|--------|
strip()  | 문자열 양쪽 공백 삭제
rstrip() | 문자열의 오른쪽 공백 삭제
lstrip() | 문자열의 왼쪽 공백 삭제

join
split
center
ljust
rjust
zfill

