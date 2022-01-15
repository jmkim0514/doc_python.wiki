처음과 마지막을 알려주는 For 구문

```python
for i, di in enumerate(list_data):
    if i==0: #<== First
    elif i==(len(list_data)-1): #<== Last

```

아래 구문에서 data가 None 이면 while 문을 빠져나온다.
```python
while data:
    cnt +=1
```