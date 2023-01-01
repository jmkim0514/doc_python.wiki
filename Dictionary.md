## for문에서 k, v 모두 출력
```python
for k in dict_info:
    print(k) # key

for v in dict_info.values():
    print(v) # value

for k, v in dict_info.items()::
    print(k) # key
    print(v) # value
```

## dict 함수
```python
dict_info = {'A':1, 'B':2}
dict_info.keys()
>>> ['A', 'B']
dict_info.values()
>>> [1, 2]
dict_info.items()
>>> [('A', 0), ('B', 1)]
list(dict_info.items())[0]
>>> ('A', 0)
```

## 특정 Key 확인
#### dict.get("key_name")
- key 가 있는지 확인한다.
- 해당 key_name 있으면 value를 return 하고 없으면 None을 Return 한다.
- None은 거짓이다.

```python
for k, v in dict_json["pin"].items():
    if v.get("clock"): print (v["clock"])
    else             : print ("False")
```

#### dict.get("key_name", output_string)
- key_name을 확인하여 없으면 output_string을 출력한다.
- 있으면 data를 출력하고, 없으면 None을 출력하기 때문에, 만약 data가 None이면 data인지 없는 건지 구분이 안될 수 있다 주의하여 사용하도록
- None은 거짓이다.

```python
if json.get('top', 'nokey')=='nokey'):
    json['top'] = {'modname':'', 'ports':[]}
```

#### in 연산자 사용
- key in dict
```python
dict_port = {'o_a':  , 'o_b':  , 'o_c':}

'o_a' in dict_port
>>> True

'hi' in dict_port
>>> False
```

#### Merge
- 여러개의 dict를 합쳐야 할때 다음 2가지 방법 사용
- 방법1 : {**dict_1, **dict_2}
- 방법2 : dict_1 | dict_2  # python3.9 이상

```python
dict_1 = {"a": 1, "b": 2}
dict_2 = {"c": 3, "d": 4}

{**dict_1, **dict_2}
>>> {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

#### Update
```python
dict_1 = {"a": 1, "b": 2}
dict_2 = {"c": 3, "d": 4}

dict_1.update(dict_2)
>>> {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```


# 정렬
#### Sorted() 함수 사용
- items() 함수를 사용하여 key, value를 return하고
- sorted(dict[, reverse=True]) 함수를 사용하여 정렬한다.
- sorted() 함수의 reverse=True 를 사용하면 역 정렬된다.
```python
dict_data = {"D":1, "C": 2, "B": 3, "A": 4}
result = sorted(dict_data.items())
print (result)
>>> [('A', 4), ('B', 3), ('C', 2), ('D', 1)]
result = sorted(dict_data.items(), reverse=True)
print (result)
>>> [('A', 4), ('B', 3), ('C', 2), ('D', 1)]
```
#### Value 정렬
- key=operator.itemgetter(0)는 key를 0번째 인덱스 기준으로 정렬
- key=operator.itemgetter(1)는 value를 0번째 인덱스 기준으로 정렬
- 오름 차순으로 정렬된다.
```python
import operator
dict_data = {"D":1, "C": 2, "B": 3, "A": 4}
result = sorted(dict.items(), key=operator.itemgetter(0))
print (result)
>>> [('A', 4), ('B', 3), ('C', 2), ('D', 1)]
result = sorted(dict.items(), key=operator.itemgetter(1))
print (result)
>>> [('D', 1), ('C', 2), ('B', 3), ('A', 4)]
```
