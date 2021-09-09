# Argparse
- 인수를 정의하여 명령의 도움말(help) 표시를 자동으로 생성하는 기능이 있음
- 최소한의 코드로도 사용자가 쉽게 명령 줄 도구 작성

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

### ArgmentParser  
- prog : 프로그램의 이름 (기본값: sys.argv[0], 본 python file 이름
- usage : 프로그램의 이용 방법을 문자열로 지정한다.
- description : 인자 도움말 전에 표시할 텍스트 (기본값: None)
- epilog : 인수의 help 뒤에 표시되는 문자열을 지정 (기본값: None)
- prefix_chars : 선택 인자 앞에 붙는 문자 집합 (기본값: "-")
- add_help : -h 옵션을 parser에 추가할지 여부 지정 (기본값: True)

### add_argument() method
    args.add_argument ( name ... [, action][, nargs][, const]... )

- name : 옵션 이름, 여러개 기술 가능하고, '-' prefix가 한개 이상 붙어야 한다. 같은 이름은 중복 불가하다.
    - example: -f 또는 --input, ---output)
- action : 인수에 값이 주어질 때의 액션을 지정한다. (default: 'store')
- default : 값이 주어지지 않을 때의 기본값을 지정한다.
- help : 인자가 하는 일에 대한 간단한 설명
- required : 옵션이 반드시 필요한지? (True:mandatory, False: optional)
- dest : parse_args()가 반환하는 attribute 이름. 
- type : 명령행 인자를 선언한 type으로 변환해준다. (ex: str, int)


### Examle) run_regmap_excel.py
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



