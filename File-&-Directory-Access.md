# File Read

```python
# Case.1
fp = open(file_path, 'r')

for line in fp.readlines():
    line = line.strip()

# Case.2
with open(file_path, "r") as f:
    for line in f:
        print (line)
```

# File Write
```python
# CASE.1
fp = open(file_path, 'w')
fp.write(string)
fp.close()

# Case.2
with open(file_path, 'w') as f:
    f.write("1st write\n")

# Case.3 - append
with open(file_path, 'a') as f:
    f.write("2nd write\n")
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
path 객체 생성, 아래 표에서 p는 Path의 객체를 의미한다.
```python
p = Path('.)
```
시스템에 따라서 아래중 하나로 생성된다.
pathlib.PosixPath(file_path) : 윈도우 이외의 구상 파일 시스템 경로를 나타냄
pathlib.WindowsPath(file_path) : 윈도우 구상 파일 시스템 경로를 나타냄

**Function**|**Description**|**Return**
:--------|:--------|:--------
p.joinpath('folder') | 경로 연결하기, os.path.join 과 같은 기능
p_new = p / 'folder' | 경로 연결하기, os.path.join 과 같은 기능
p.cwd()        |현재 dir을 나타내는 경로 obj를 반환, class method이다. |path obj
p.chmod(mode)  |path permission을 변경한다 | None
p.exists()     |폴더 / 파일 존재하면 True       |bool
p.glob(pattern)|Path가 가리키는 dir 아래의 pattern과 일치하는 파일을 반환, **/ 패턴은 현재 dir과 모든 sub dir를 검색한다. |발생자
p.is_dir()     |Path가 dir이면 True 반환  |bool
p.is_file()    |Path가 file이면 True 반환 |bool
p.iterdir()    |Path 아래 존재하는 file/dir 를 객체로 반환 |발생자
p.mkdir(mode=0o777,parents=False)|Path를 새로운 dir로 생성한다. |None
p.rename(target)|Path의 이름을 변경. 인수 target에는 문자열이나 경로객체를 지정 |None
p.resolve()     |Path를 절대 경로로 하고, symbolic link를 해제한다. |path obj
p.rmdir()       |Path가 가리키는 dir를 삭제한다 |None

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

참조: https://docs.python.org/ko/3/library/pathlib.html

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

# 파일 복사하기
shutil에는 파일/파일 속성등을 복사하는 method가 있다.
**Function**|**Description**|**Return**
:--------|:--------|:--------
copymode (src, dst, *, follow_symlink=True) |권한을 scr에 dst로 복사     |None
copystat (src, dst, *, follow_symlinks=True) |권한, 최종접근시가, 최종 변경시간 및 기타 파일 정보를 src에서 dst로 복사 |None
copy (src, dst, *, follow_symlinks=True) |파일 src를 파일 또는 디렉터리를 가리키는 dst로 복사 |str
copy2 (src, dst, *, follow_symlinks=True) |copy()와 같은 기능에 추가로 모든 메타 데이터를 복사 |str

# Directory remove, move
shutil에는 dir의 재귀적인 복사, 삭제, 이동이 가능
**Function**|**Description**|**Return**
:--------|:--------|:--------
ignore_patterns(*patterns)                      |patterns에 glob 형식의 문자열을 여러개 지정할 수 있다 |호출가능 객체
rmtree(path, ignore_errors=False, onerror=None) |None
move (src, dst)                                 |str

# Directory 통째로 복사
특정 디렉터리 아래 구조를 그대로 다른 위치로 복사한다. 디렉터리 이름을 반환한다.

```python
copytree (
    str,               # source dir
    dst,               # target dir, 이미 존재할 때는 예외가 발생한다.
    symlinks=False,    # 참이면 sym link는 복사 후에도 sym link가 되나 거짓이면 link 파일 차체 복사
    ignore=None,       # 제외할 파일을 결정하는 호출 가능 객체를 지정
    copy_function=copy2,   # 목사에 사용할 호출 기능 개체를 지정
    ignore_dangling_symlinks=False) # 참이면 인수 symlink가 거짓일때, 링크 참조 위치가 존재하지 않더라도 오류로 취급하지 않는다.
```

# 압축 파일 생성과 압축 해제
압축 파일을 생성한다. 생성한 압축 파일 이름을 return 한다.
```python
make_archive (
    base_name,  # 지정한 문자열에 확장자가 추가된 압축 파일이 생성
    format[,    # 압축 포맷을 지정
    root_dir[,  # 압축 파일의 루트 dir를 지정, 기본값은 현재 dir
    base_dir[,  # 압축을 시작할 dir를 지정, 기본값은 현재 dir
    verbose[,   # 사용하지 않음
    dry_run[,   # 압축 파일을 생성하지 않고 로그 출력만 실행
    owner[,     # 생성된 압축 파일의 소유자를 지정
    group,[,    # 생성된 압축 파일의 그룹을 지정
    loffer]]]]]] # 로그 출력에 사용할 로거를 지정
)
```

압축 파일을 해제한다.
```python
unpack_archive(
    filename[,    # 해제할 대상 찹축 파일의 결로를 지정
    extract_dir[, # 압축을 풀 위치가 될 dir 를 지정
    format]]      # 해제에 이용할 압축 포맷을 지정
)
```

```
Example)
/tmp/  
  ⨽ exmple\  
      ⊢ fuga.txt  
      ⊢ hoge.txt  
      ⨽ piyo.txt  
```

```python
shutil.make_archive (
    base_name='example',
    format="gztar',
    root_dir='/tmp/,
    base_dir='example')
#==> /tmp/example.tar.gz

shutil.unpack_archive (
    filename='example.tar.gz',
    extract_dir='/home/testuser')

```


