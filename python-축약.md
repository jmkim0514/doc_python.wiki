
list를 enumerate 한 i(index), v(value) 값을 바로 dict 형태로 저장한다.
```python
data = ['a', 'b', 'c', 'd']
dict_data = {i:v for i, v in enumerate(data)}
print (dict_data)
==> {0: 'a', 1: 'b', 2: 'c', 3: 'd'}
```