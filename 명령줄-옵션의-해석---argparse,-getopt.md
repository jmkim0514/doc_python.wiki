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

print(args.decimal)
```

### add_argument() method
    args.add_argument ( name ... [, action][, nargs][, const]... )

- name : 옵션 이름, 여러개 기술 가능하고, '-' prefix가 한개 이상 붙어야 한다. 같은 이름은 중복 불가하다.
    - example: -f 또는 --input, ---output)
- action : 명령행에서 이 인자가 발결될 때 수행할 액션의 기본형
- help : 인자가 하는 일에 대한 간단한 설명
- required : 옵션이 반드시 필요한지? (True:mandatory, False: optional)
- dest : parse_args()가 반환하는 attribute 이름

### Examle) run_regmap_excel.py
- python code
```python
parser = argparse.ArgumentParser(description="Register Documentation (Excel) Generator")
parser.add_argument('-i', dest="input_file", required=True, help="input file path (regmap.txt)")
parser.add_argument('-o', dest="output_file", required=True, default='dev', help="output file path (excel.xlsx)")
args = parser.parse_args()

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