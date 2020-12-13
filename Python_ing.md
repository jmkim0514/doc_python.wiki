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