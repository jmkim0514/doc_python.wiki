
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
