# Baisc
List 확장 : extend
https://wikidocs.net/14 참조
```python
a = [1, 2, 3]
a.extend([4, 5])
print(a)
>>> [1, 2, 3, 4, 5]
```

# 중복제거 방법
#### Set을 이용한 방법
- Set 자료구조의 특징은 중복이 없다.
- List 를 set type으로 변경해 중복을 제거하고 다시 list로 변환한다.
- 기존 list 순서는 변경된다. (순차적으로 저장되나 compiler마다 다를 수 있음)
```python
list_data = [3, 2, 1, 3, 2, 1]
result = set(list_data)
print (result)
>>> {1, 2, 3}
result = list(result)
print(result)
>>> [1, 2, 3]
```

#### 2중 for문을 이용한 방법
- 왼쪽으로 첫 번째 data가 저장되고 나머지 중복 data는 삭제 된다.
```python
list_data = [3, 2, 1, 3, 2, 1]
result = []
for i in list_data:
    if i not in result:
        result.append(i)
print(result)
>>> [3, 2, 1]
```

#### Dictionary를 이용한 방법
- List 값을 Key로 변경하고 Value는 None 으로 변경한다.
- list() 함수를 사용하여 다시 list type으로 변경한다.
- 왼쪽으로 첫 번째 data가 저장되고 나머지 중복 data는 삭제 된다.
- python3.7 ver 이상 부터 dict 는 key 값을 넣는 순서대로 저장된다.
```python
list_data = [3, 2, 1, 3, 2, 1]
result = dict.fromkeys(list_data)
print(result)
>>> {3: None, 2: None, 1: None}
result = list(result)
print(result)
>>> [3, 2, 1]
```

