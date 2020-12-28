### import 사용 방법
module : 특정 기능을 .py 파일 단위로 작성

package : 특정 기능과 관련된 여러 module을 묶은 것

library : 모듈과 package
```python
# module 가져오기 (import mod_name
import math
math.pi
# module 이름 지정하기 (import mod_name as func_name) 
import math as m
m.pi
# module에서 일부만 가져오기 (from mod_name import var/def/class/*)
from math import pi
```
### type으로 class 생성
```python
Pig = type('Mammal', (Animal,), {'a':10, 'b':20})
class Mammal (Animal);
    a = 10
    b = 20
```

## 다음 Error 발생할 때 : write() missing 1 required positional argument: 'f'
```python
class Ports(object):
    def write(self, f):

# case1.
Ports.write('file_name.xml')
--> write() missing 1 required positional argument: 'f'

# case2.
a = Ports  #<--- 괄호가 빠졌다 주의
a.write('file_name.xml')
--> write() missing 1 required positional argument: 'f'

# case3.
a = Ports()
a.write('file_name.xml')
```
Ports 클래스의 method를 호출하면, 해당 method를 호출한 객체 자신을 자동으로 첫번째 인자(self)로 넘겨준다.
그런데 메모리에 해당 클래스의 인스턴스가 없어 인자가 빠졌다고 오류가 발생함



