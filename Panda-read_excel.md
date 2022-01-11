
```python
df_sheet = pd.read_excel(excel_file_i, sheet_name=sheet_name)
df_table = pd.DataFrame(df_sheet.values[s:e]).dropna(axis=1, how='all').dropna(axis=0, how='all')
list_col = df_table.values[:][0]
```
- sheet_name이 None 이면 모든 sheet를 읽어 온다.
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
