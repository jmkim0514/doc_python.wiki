# Read Excel
```python
df_sheet = pd.read_excel(excel_file_i, sheet_name=sheet_name)
df_sheet = pd.read_excel(excel_file_i, sheet_name=sheet_name, usecols=list(range(8)))
df_sheet = pd.read_excel(excel_file_i, sheet_name=sheet_name, usecols=list(range(8))).fillna('')
df_table = pd.DataFrame(df_sheet.values[s:e]).dropna(axis=1, how='all').dropna(axis=0, how='all')
list_col = df_table.values[:][0]
```
- sheet_name이 None 이면 모든 sheet를 읽어 온다.
- usecols=list(range(8)) : 8개의 column 을 읽어온다.
- fillna('') : 없는 cell 은 ''으로 채운다.
- dropna(axis=0, how='all') : row이 모두 NaN 이면 해당 col 삭제
- dropna(axis=1, how='all') : col 이 모두 NaN 이면 해당 col 삭제
- df_table 은 2D list 형태 이다. [[row_0, row_1, ...], [row_0, row_1, ...], ...]
    - df_table.values[:][0] 는 첫번 째 col 을 의미한다. ([row_0, row_1, ...])


```python
df = pd.read_excel(excel_path_i, sheet_name=sheet_name_i).dropna(axis=0, how='any', subset=['port_type']).dropna(axis=1, how='all').fillna('')
df = df.set_index('port_type')
df.loc['MAIN']
df.loc['SI']

df.loc['MI']
```
- dropna(axis=0, how='any', subset=['port_type']) : port_type 에서 NaN 있으면 해당 row 삭제
- dropna(axis=1, how='all') : col 이 모두 NaN 이면 해당 col 삭제
- fillna('') : NaN 을 공백으로 대체
- df.set_index('port_type') : port_type 을 index로 함


```python
import pandas as pd
col_data = ['addr_start', 'addr_end', 'check']
df_excel = pd.read_excel(excel_file, sheet_name="regmap").dropna(axis=0, how='all', subset=['addr_start', 'addr_end']).fillna('')
df_table = pd.DataFrame(df_excel.values[1:], columns=col_data).to_dict('records')

df_table.index
>> Int64Index([2,3,4,5,6], dtype='int64')
df_table.columns
>>> Index['addr_start', 'addr_end', 'check'], dtype='object')
df_table.values
>>> [['00000000', '0000FFFF', 1.0]
>>>  ['10000000', '1000FFFF', 2.0]
>>>  ['40000000', '4000FFFF', '']]


```
- excel_file : 엑셀 파일  
- sheet_name : 시트 이름
- usecols : 불러올 칼럼의 인덱스 번호나 이름을 지정
- dropna : drop 시킬 row 열 지정
   - axis=0 : row 삭제
   - how='all' : 아래 subset 항목이 모두 공백인 경우 drop
   - how='any' : 아래 subset 항목이 하나라도 공백인 경우 drop
   - subset=[offset, dir] : 엑셀 문서의 인덱스 이름을 의미
   - how=all, subset=[offset, dir] : offset/dir 인덱스 모두 공백인 경우 drop 한다.
- fillna('') : 공백인 cell 은 '' 처리 한다.
- columns=col_data : col_data 인덱스만 출력
- df_excel.value[1:] : 첫번째 열 제외




# Example
Excel Table
|interface|port|dir|msb|lsb
|:--|:--|:--|:--|:--
|si_apb3|i_psel|input|0|0|
| |i_penable|input|0|0|
| |i_pwrite|input|0|0|

```python
df_sheet = pd.read_excel(excel_file_i, sheet_name='si_interface')
print (df_sheet)
>>   interface     port    dir  msb  lsb
>>0  si_apb3     i_psel  input    0    0
>>1      NaN  i_penable  input    0    0
>>2      NaN   i_pwrite  input    0    0

print (df_sheet.index)
>> RangeIndex(start=0, stop=3, step=1)

print (df_sheet.columns)
>> Index(['protocol', 'port', 'dir', 'msb', 'lsb'], dtype='object')

print (df_sheet.values)
>>[['si_apb3', 'i_psel', 'input', 0, 0],
>> [nan, 'i_penable', 'input', 0, 0],
>> [nan, 'i_pwrite', 'input', 0, 0]]
```

# 기타 Function

셀 내에서 줄바꿈 할때 : text_wrap True 한다.

```python
#modifyng output by style - wrap
workbook  = writer.book
worksheet = writer.sheets['Sheet1']
wrap_format = workbook.add_format({'text_wrap': True})
```

Pandas에서 셀을 읽을 때 Excel 시트에 셀이 채워졌는지 확인할 수 있습니다.  
Pandas 라이브러리의 read_excel 함수를 사용하여 Excel 파일을 Pandas DataFrame으로 읽은 다음  
DataFrame 또는 Series의 notnull 메서드를 사용하여 셀이 채워졌는지 여부를 확인할 수 있습니다.

```python
import pandas as pd

df = pd.read_excel("your_file.xlsx")

for col in df:
    print(f"{col}: {df[col].notnull().sum()} filled cells")
```

