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

# if/for/list Comprehensions (축약)

```python
num = range(10)
res = []
for i in range(10):
    if num[i]%3==0 or num[i]%7==0:
        res.append(num[i])

#=> Comprehensions
res = [i for i in range(10) if x%3==0 or i%7==0]
```

```python
if x>0: value = 10
else  : value = 20

#-==> Comprehensions
value = 10 if x>10 else 20
```

```python
x = 10
if   x>7 : value = 10
elif x==7: value = 20
else     : value = 30

#-==> Comprehensions

value = 10 if x>7 else (20 if x==7 else 30)

#-==> Comprehensions (dict를 이용한 방법)
value = {x>7:10, x<7:30}.get(True, 20)
```




f 함수 입력이 True면 'YES', False면 'NO'가 출력된다.
```python
def f(v):
    print ('YES' if v else 'NO')
```

```python
def op(in_i):
    return in_i*2
#-==> Comprehensions
out = []
out = [op(i) for i in list_result]
```

```python
flag_even = True if len(i_id)%2==0 else False
```




