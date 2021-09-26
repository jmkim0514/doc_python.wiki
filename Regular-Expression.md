# Meta Characters

|<center>기호</center> |<center>의미</center> |
|:--------:|:--------|
| *    | 바로 앞에 있는 문자, 하위 표현식이 0번 이상 반복됨을 나타낸다. |
| +    | 바로 앞에 있는 문자, 하위 표현식이 1번 이상 반복됨을 나타낸다. |
| []   | 대괄호 안에 있는 문자 중 하나가 나타난다. |
| ()   | 괄호 안의 정규식을 하위 표현식 그룹으로 생성 |
| .    | 어떠한 형태든 문자 1자를 나타낸다. |
| ^    | 바로 뒤에 있는 문자, 하위 표현식이 문자열 맨 앞에 나타난다. |
| $    | 바로 앞에 있는 문자, 하위 표현식이 문자열 맨 뒤에 나타난다. |
| {m}  | 바로 앞에 있는 문자, 하위 표현식이 m회 반복된다. |
| {m,n}| 바로 앞에 있는 문자, 하위 표현식이 m번 이상, n번 이하 나타난다. |
| \|   | \| 로 분리된 문자, 문자열, 하위 표현식 중 하나가 나타난다. |
| [^]  | 대괄호 안에 있는 문자를 제외한 문자가 나타난다. |


sub method를 이용하면 정규 표현식과 일치하는 부분을 다른 문자로도 바꿀 수 있다.  
compile method에 정규 표현식을 지정한 후 sub method 첫 번째 인수에 바꿀 문자열을 입력하고  
두 번째 인수에 대상 문자열을 입력한다.  
그러면 대상 문자열에서 정규 표현식과 일치하는 부분이 바꿀 문자열로 바뀐다.  
```python
p = re.compile("(내|나의|내꺼)") 

In[] : p.sub("그의", "나의 물건에 손대지 마시오.")
out[] : 
'그의 물건에 손대지 마시오.'
```

# Basic Function
## re.search()
지정된 문자열이 정규 표현에 일치하는지 확인한다. 일치하면 객체를 반환하고, 그렇지 않으면 None Return
```python
re.search (pattern, string, flags=0)
#- pattern : 정규 표현 문자열을 지정한다. 
#- string : 정규 표현에 일치하는지 확인할 문자열을 지정한다.
#-  flags : 정규 표현을 컴파일할 때, 동작을 변경하는 플래그를 지정한다.
```

## re.match()
search와 다르게 문자열의 맨 앞글자부터 일치하는지 확인한다.
```python
re.match (pattern, string, flags=0)
#- args 의미는 re.search() 와동일
```

## re.compile() - ⭐
지정된 정규 표현을 컴파일 하여 정규 표현 객체를 반환한다.
```python
re.compile (pattern, flags=0)
```

정규 표현 Method (compile only)
**Method Name**|**Description**|**Return Value**
:--------|:--------|:--------
search (string[, pos[, endpos]])   |지정한 문자열이 정규 표현에 일치하는지 반환             |매치객체 or None
match (string[, pos[, endpos]])    |search()와 달리 맨 처음부터 확인                       |매치객체 or None
fullmatch (string[, pos[, endpos]])|지정한 문자열 전체가 정규 표현에 일치하는지 반환        |매치객체 or None
split (string[, maxsplit=0])       |지정한 문자열을 정규 표현 패턴에 일치하는 문자열로 분활 |문자열 list
sub (repl, string, count=0)        |문자열 안의 정규 표현 패턴에 일치한 문자열을 repl로 치환|str
findall (string[, pos[, endpos]])  |지정한 문자열 안의 정규 표현에 일치한 문자열을 list로 반환|문자열 list
finditer (string[, pos[, endpos]]) |지정한 문자열 안의 정규 표현에 일치한 매치 객체를 반복자로 반환|매치객체 또는 None

- pos, endpos : 처리할 위치를 나타낸다.
- maxsplit :  분활할 최대 개수
- count : 변환하는 상한을 지정한다.






