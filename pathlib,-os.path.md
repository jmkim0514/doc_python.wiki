# Example

없는 연속 폴더 자동 생성하기
```python
import os
path = 'input/test/test/filename.v'
file_name = os.path.basename(path)
>> filename.v
file_path = os.path.dirname(path)
>> input/test/test
if not os.path.isdir(file_path):
    os.makedirs(file_path)
```


# pathlib

경로 관리를 객체로 처리한다. os.path 와 유사한 기능을 한다.
OS 에 따라 PosixPath (리눅스), WindowsPath(윈도우)로 생성된다.
다음 방법으로 객체를 생성한다.

```python
from pathlib import Path, PurePath

p = Path('.')
```

### Path Method Table

**Function**|**Description**|**Return**
:--------|:--------|:--------
p.joinpath('folder') | 경로 연결하기, os.path.join 과 같은 기능 |str
p_new = p / 'folder' | 경로 연결하기, os.path.join 과 같은 기능 |str
p.name         |Full 파일 이름 (eg. file_name.txt)   |str
p.stem         |파일 이름만 (eg. file_name)          |str
p.suffix       |확장자 (ex. .txt)                    |str
p.parent       |부모 경로, 파일 이름을 제외한 경로    |str
p.cwd()        |현재 dir을 나타내는 경로 obj를 반환, class method이다. |path obj
p.chmod(mode)  |path permission을 변경한다 | None
p.exists()     |폴더 / 파일 존재하면 True       |bool
p.is_dir()     |Path가 dir이면 True 반환  |bool
p.is_file()    |Path가 file이면 True 반환 |bool
p.iterdir()    |Path 아래 존재하는 file/dir 를 객체로 반환 |발생자
p.touch()      |사용시에 동일한 경로의 파일이 있는 경우 오류를 발생하지만, exist_ok=True로 실행했을 경우 오류는 무시된다. |
p.unlink()     |사용시 symbolic 링크인 경우 링크가 끊어진다. 제거하고자 하는 파일이 이미 없는 경우 오류를 발생하지만 missing_ok=True인 경우 (python 버전 3.8 이상)  오류는 무시된다. | 
p.rename(target)|Path의 이름을 변경. 인수 target에는 문자열이나 경로객체를 지정 |None
p.resolve()     |Path를 절대 경로로 하고, symbolic link를 해제한다. |path obj
p.rmdir()       |Path가 가리키는 dir를 삭제한다 |None
p.mkdir(mode=0o777,parents=False)|Path를 새로운 dir로 생성한다. parent=True인 경우 부모 경로가 없는 경우 부모 경로를 생성한다. False이 경우 오류 발생|None
p.glob(pattern)|Path가 가리키는 dir 아래의 pattern과 일치하는 파일을 반환, **/ 패턴은 현재 dir과 모든 sub dir를 검색한다. |발생자
p.open('w')    |파일 열때 사용, open()과 같은 동작 |
p.read_text()  |파일 read, open/close 필요 없음   |
p.write_text() |파일 write, open/close 필요 없음   |
p.read_bytes() |byte 단위 파일 read, open/close 필요 없음   |
p.write_bytes()|byte 단위 파일 write, open/close 필요 없음   |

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

open, write_text/read_text
```python
p = Path("./input/file.txt")
file = p.open('w')
file.close()

with p.open("r") as f:
    print(f.readline())

p.write_text("hello")
print(p.read_text)
```

참조: https://docs.python.org/ko/3/library/pathlib.html


# os.path

### File Path  Operation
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