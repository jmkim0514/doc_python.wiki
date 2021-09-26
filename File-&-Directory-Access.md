### File Read

```python
fp = open(file_path, 'r')

for line in fp.readlines():
    line = line.strip()
```

### File Write
```python
fp = open(file_path, 'w')
fp.write(string)
fp.close()
```

# File Path  Operation
**Function**|**Description**|**Return**
:--------|:--------|:--------
abspath(path)  |file path의 절대 경로 return  |str/bytes
basename(path) |file path의 마지막 이름 return (path or filename) |str/bytes
dirname(path)      |파일 이름을 제외한 dir return          |str/bytes
exits(path)        |파일 path가 존재하면 True 아니면 False |bool
join(path, *paths) |인수들을 file path로 결합              |str/bytes
split(path)        |path와  filename 으로 분리하여 return  |tuple

```python
import os.path
os.path.abspath(".")
#==> 'C:\\Users\\jmkim\\GitHub\\__imsi'
s  = os.path.join('home', 'path0', 'path1.txt')
os.path.basename(s)
#==> 'path1.txt'
os.path.dirname(s)
#==> 'home\\path0'
os.path.split(s)
#==> ('home\\path0', 'path1.txt')
```

# Path 
참조: https://docs.python.org/ko/3/library/pathlib.html

pathlib.PosixPath(file_path) : 윈도우 이외의 구상 파일 시스템 경로를 나타냄
pathlib.WindowsPath(file_path) : 윈도우 구상 파일 시스템 경로를 나타냄

**Function**|**Description**|**Return**
:--------|:--------|:--------
Path.cwd()        |현재 dir을 나타내는 경로 obj를 반환, class method이다. |path obj
Path.chmod(mode)  |path permission을 변경한다 | None
Path.exists()     |path가 존재하면 True       |bool
Path.glob(pattern)|Path가 가리키는 dir 아래의 pattern과 일치하는 파일을 반환, **/ 패턴은 현재 dir과 모든 sub dir를 검색한다. |발생자
Path.is_dir()     |Path가 dir이면 True 반환  |bool
Path.is_file()    |Path가 file이면 True 반환 |bool
Path.iterdir()    |Path 아래 존재하는 file/dir 를 객체로 반환 |발생자
Path.mkdir(mode=0o777,parents=False)|Path를 새로운 dir로 생성한다. |None
Path.rename(target)|Path의 이름을 변경. 인수 target에는 문자열이나 경로객체를 지정 |None
Path.resolve()     |Path를 절대 경로로 하고, symbolic link를 해제한다. |path obj
Path.rmdir()       |Path가 가리키는 dir를 삭제한다 |None

```python
from pathlib import Path
p = Path('.') # current path
for i in p.iterdir():
  print(i):
#==> newfile.txt  # file
#==> test         # folder
list( p.glob("*.*") )     # 현재 폴더의 모든 파일
list( p.glob("**/") )     # 현재 및 하위의 모든 폴더
list( p.glob("**/*.*") )  # 현재 및 하위의 모든 파일
list( p.glob("**/*.*") )  # 현재 및 하위의 모든 *.txt 파일
```

# 임시 파일 생성 - TempraryFile()
```python
TemporaryFile (mode='w+b',       # 기본설정 'w+b'
               buffering=None,   # open() 함수와 동일
               encoding=None,    # open() 함수와 동일
               newline=None,     # open() 함수와 동일
               suffix=None,      # 임시파일의 이름의 suffix
               prefix=None,      # 임시파일의 이름의 prefix
               dir=None)         # 임시파일을 생성할 dir
```

```python
import tempfile
# tmp 파일 생성해서 다시 읽어 print
with tempfile.TemporaryFile() as tmp:
    tmp.write(b'test test test\n')
    tmp.seek(0)
    print(tmp.read())

tmp = tempfile.TemporaryFile()
tmp.name # 임시파일 이름
#==> 'C:\\Users\\Temp\\tmpx67zfms2'
tmp.write('hi')
#==> ERROR : a bytes-like object is required, not 'str'
tmp.write(b'hi')
#==> OK

# 명시적으로 임시 파일 삭제
tmp.close() 
```

# 임시 폴더 생성 - TemporaryDirectory()
임시 directory 생성
```python
TemporaryDirectory(
    suffix ="",    # 지정된 문자열로 임시 폴더이름 생성(suffix)
    prefix ='tmp', # 지정된 문자열로 임시 폴더이름 생성(prefix)
    dir    = None) # 임시 파일을 생성할 부모 dir 지정
```
Example)
```python
with tempfile.TemporaryDirectory() as tmpdirname:
...     print('created temporary directory', tmpdirname)

tmpdir = tempfile.TemporaryDirectory(prefix='hi_')
tmpdir.name
tmpdir.cleanup()

```

# 파일 이름 매치 - fnmatch()

**Function**|**Description**|**Return**
:--------|:--------|:--------
fnmatch(filename, pattern)    |filename이 pattern과 일치하면 True, OS가 대소문자를 구분하지 않으면 그에 따른다 |bool
fnmatchcase(filename, pattern)|대소문자를 구분하여 매치한다. |bool
filter(names, pattern)| 파일 이름의 리스트로부터 패턴과 일치하는 요소만을 반환 |list
translate(pattern)    |패턴을 정규 표현 형식으로 변환한다.                    |str

**Pattern**|**Description**
:--------|:--------
*     |모든 것과 일치
?     |모든 단일 문자와 일치
[seq] |seq의 모든 문자와 일치
[!seq]|seq에 없는 모든 문자와 일치


```python
import fnmatch, re
pattern = 'hoge??.py'   # pattern
fnmatch.fnmatch('Hoge01.py', pattern)
#==> True   # 숫자는 ??에 일치
fnmatch.fnmatchcase('Hoge02.py', pattern)
#==> False  # 대소문자 일치해야 함 fnmatchcase
fnmatch.filter(['hoge,py', 'hoge00.py', 'hoge01.py'], pattern)
#==> ['hoge00.py', 'hoge01.py']
fnmatch.translate(pattern)
#==> '(?s:hoge..\\.py)\\Z'    # 정규표현 형식으로 변환
re_pattern = re.compile(_)    # 패턴을 컴파일해서 재사용하는 예
re_pattern.match('hogege.py')
#==> <re.Match object; span=(0, 9), match='hogege.py'>
```

# Unix 스타일 경로명 패턴 확장 - glob
glob 모듈은 유닉스 셸이 사용하는 규칙에 따라 지정된 패턴과 일치하는 모든 경로명을 찾습니다. 하지만 결과는 임의의 순서로 반환합니다.

**Function**|**Description**|**Return**
:--------|:--------|:--------
glob (pathname)   |pathname에 주어진 패턴과 일치하는 파일이나 디렉터리 list 반환 |list
iglob (pathname)  |glob() 과 같은 내용을 리스트가 아닌 발생자로 반환             |발생자
escape (pathname) |모든 특수문자('?', '*', '[')를 이스케이프 처리                |str

```python
import glob
glob.glob('./[0-9].*')
#==> ['./1.gif', './2.txt']
glob.glob('*.gif')
#==> ['1.gif', 'card.gif']
glob.glob('?.gif')
#==> ['1.gif']
glob.glob('**/*.txt', recursive=True)
#==> ['2.txt', 'sub/3.txt']
glob.glob('./**/', recursive=True)
#==> ['./', './sub/']
```