# Argparse
- 인수를 정의하여 명령의 도움말(help) 표시를 자동으로 생성하는 기능이 있음
- 최소한의 코드로도 사용자가 쉽게 명령 줄 도구 작성

### ArgmentParser Object
```
class argparse.ArgumentParser(
  prog=None, usage=None, description=None, epilog=None, parents=[], 
  formatter_class=argparse.HelpFormatter, prefix_chars='-', fromfile_prefix_chars=None, 
  argument_default=None, conflict_handler='error', add_help=True, allow_abbrev=True
)
```
- prog : 프로그램의 이름 (기본값: sys.argv[0], 본 python file 이름
- usage : 프로그램의 이용 방법을 문자열로 지정한다.
- description : 인자 도움말 전에 표시할 텍스트 (기본값: None)
- epilog : 인수의 help 뒤에 표시되는 문자열을 지정 (기본값: None)
- prefix_chars : 선택 인자 앞에 붙는 문자 집합 (기본값: "-")
- add_help : -h 옵션을 parser에 추가할지 여부 지정 (기본값: True)

### add_argument() Method
```
ArgumentParser.add_argument(
  name or flags...
  [, action][, nargs][, const][, default][, type][, choices]
  [, required][, help][, metavar][, dest]
)
```

- name
  - "-" 접두사가 있을 때 optional, 없을때 positional arguments라 한다. 여러 개 기술 가능
  - optional arguments : "-" prefix
    - example: -f 또는 --input, ---output)
  - positional arguments : "-" prefix가 없이 기술했을 때
- default
  - 값이 주어지지 않을 때의 기본값을 지정한다.
- action
  - 인수에 값이 주어질 때의 액션을 지정한다.
  - "store" : 인자 값을 저장 (default)
  - "store_const" : const 키워드 인자에 의해 지정된 값을 저장
  - "store_true"/"store_false" : 각각 true 와 false를 저장. arg 있으면 True, 없으면 False를 return
  - "append" : 리스트를 저장하고 각 인자 값을 리스트에 추가.
  - "count" : 키워드 인자가 등장한 횟수를 계산.
  - "help" : 현재 파서의 모든 옵션에 대한 완전한 도움말 메시지를 출력하고 종료한다.
  - "version" : add_argument() 호출에서 version= 키워드 인자를 기대하고, 호출되면 버전 정보를 출력하고 종료한다.
  - "extend" : 리스트로 저장하고 각 인자 값으로 리스트를 확장한다.

- help
  - 인자가 하는 일에 대한 간단한 설명
- required
  - 옵션이 반드시 필요한지? (True:mandatory, False: optional)
- type
  - 명령행 인자를 선언한 type으로 변환해준다. (ex: str, int)
- choices
  - 인자로 허용되는 값의 컨테이너
  - eg. choices=range(1, 4), choices=['add','sub','mul','div']
- dest
  - parse_args()가 반환하는 attribute 이름. 
  - dest를 사용하지 않으면 name에서 "-"를 제거한 name을 변수로 사용한다.
  - metavar 설정이 없으면, 도움말에서 optional argument 의 이름으로 사용(대문자로 출력)
- metavar
  - 도움말에서 option미 argument의 이름으로 명시한다.



```python
import argparse

# 1단계 ArgumentParser
parser = argparse.ArgumentParser(description="사용법 테스트 입니다.")
# 2단계 add_argument
parser.add_argument("-d", "--decimal", dest="decimal", action="store")
# 3단계
args = parser.parse_args()

args.d        # d/decimal argument value
args.decimal  # d/decimal argument value
```
### Example) convert_num_bin2hex.py
- python code
```python
parser = argparse.ArgumentParser(description="Number Conversion : Binary to Hexadecimal")
parser.add_argument('-i', metavar="file_path", required=True, help="Input binary file path")
parser.add_argument('-o', metavar="file_path", required=False, default='imsi.hex', help="Output hex file path (default=imsi.hex)")
parser.add_argument('-ob', metavar="number", required=False, default='8', help="Number of hexs (default=8)")
parser.add_argument('-u', action="store_true", help="Prints hex values in uppercase. (default=lowercase)")
args = parser.parse_args()

print (args.i) # -i 의 입력 변수가 출력된다.
print (args.u) # True or False
```
- console
```
usage: convert_num_bin2hex.py [-h] -i file_path [-o file_path] [-ob number]
                              [-u]

Number Conversion : Binary to Hexadecimal

optional arguments:
  -h, --help    show this help message and exit
  -i file_path  Input binary file path
  -o file_path  Output hex file path (default=imsi.hex)
  -ob number    Number of hexs (default=8)
  -u            Prints hex values in uppercase. (default=lowercase)
```


### Example) run_regmap_excel.py
- python code
```python
parser = argparse.ArgumentParser(description="Register Documentation (Excel) Generator")
parser.add_argument('-i', dest="input_file", required=True, help="input file path (regmap.txt)")
parser.add_argument('-o', dest="output_file", required=True, default='dev', help="output file path (excel.xlsx)")
args = parser.parse_args()

args.i  #<--- i argument value
arg.o   #<--- o argument value

if os.path.isfile(args.input_file)==False:
    print ("[LOG] *E, Can not find input file = ", args.input_file)
    exit()
```

- run_regmap_excel.py -h : 실행시 아래와 같이 출력된다.
```
usage: run_regmap_excel.py [-h] -i INPUT_FILE -o OUTPUT_FILE

Register Documentation (Excel) Generator

optional arguments:  
  -h, --help      show this help message and exit  
  -i INPUT_FILE   input file path (regmap.txt)  
  -o OUTPUT_FILE  output file path (excel.xlsx)  
```


```python
parser = argparse.ArgumentParser()
parser.add_argument("-d", "--decimal", dest="decimal", action="store")
parser.add_argument("-f", "--fast", dest="fast", action="store_true")
args = parser.parse_args()

print(args.decimal)
print(args.fast)

>> run.py -d 1 -f
>> 1    #<--- args.decimal
>> True #<--- args.fast
```

# GetOpt

Example)

```python
try:
    # 여기서 입력을 인자를 받는 파라미터는 단일문자일 경우 ':' 긴문자일경우 '='을끝에 붙여주면됨
    opts, args = getopt.getopt(sys.argv[1:],"i:o:",["input=","output=","help"])
except getopt.GetoptError as err:
    print (err)
    help()
    sys.exit(1)

for opt,arg in opts:
    if ( opt == "-i" ) or ( opt == "--input"):
        print ("input file = "+arg)
    elif ( opt == "-o") or ( opt == "--output"):
        print ("ouput file = "+arg)
    elif ( opt == "-h") or ( opt == "--help"):
        help()
```

Example)
```python
def main():
  parser = argparse.ArgumentParser(description='This code is written for practice about argparse')
  parser.add_argument('X', type=float, metavar='First_number', help='What is the first number?')
  parser.add_argument('Y', type=float, metavar='Second_number', help='What is the second number?')
  parser.add_argument('--op', type=str, default='add', choices=['add','sub','mul','div'], help='What operation?')
  args = parser.parse_args()
	
  X = args.X
  Y = args.Y
  op = args.op
  print(calc(X,Y,op))

def calc(x, y, op):
  if   op == 'add': return x + y
  elif op == 'sub': return x - y
  elif op == 'mul': return x * y
  elif op == 'div': return x / y

if __name__=="__main__":
	main()
```

```
[commandline]$ python ex_calc.py -h
usage: ex_calc.py [-h] [--op {add,sub,mul,div}] First_number Second_number

This code is written for practice about argparse

positional arguments:
  First_number          What is the first number?
  Second_number         What is the second number?

optional arguments:
  -h, --help            show this help message and exit
  --op {add,sub,mul,div}
                        What operation?
```