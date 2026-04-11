
```python
inst_list = [info['instance_name'] for info in file_list]
options = ",".join(inst_list)
# option = "u_mst0, u_mst1 ... " 드롭다운 목록
port_categories = {'mst': 1, 'slv': 2, 'in': 3, 'out': 4, 'inout': 5}
```


Named Ranges 생성
- 엑셀의 "수식" -> "이름 관리자"  메뉴에 들어갔을 때 보이는 목록들을 파이썬으로 자동 생성

```python
# Named Ranges for $config sheet
for cat, offset in port_categories.items():
    # 해당 카테코기에 단 한개라도 존재하면 2 이상이 됨
    if cfg_rows[cat] > 2:
        # col 숫자를 알파벳으로 변경 1 -> A
        col_letter = get_column_letter(base_col + offset)
        # 엑셀의 절대 참조 주소 포맷(예: '$config'!$A$2:$A$10)
        range_text = f"'{config_ws.title}'!${col_letter}$2:${col_letter}${cfg_rows[cat]-1}"
        add_defined_name(wb, f"{instname}_{cat}", range_text)
```
역할: 포트 방향(in, out)이나 버스 타입(mst, slv)별로 정리된 목록에 이름을 붙여줍니다.
```text
u_mst_0_in    {i_clk, i_rstn, } // input signal list
u_mst_0_out   {mi0_wdata, .. }  // output signal list
u_mst_0_mst   {apb2.mst$._ex0_$, ...} // master busif list
u_mst_0_out   {apb2.slv$._ex0_$, ...} // slave busif list
```


```python
ws_connect = wb['$connection']
dv_main = DataValidation(type="list", formula1=f'"{options}"', allow_blank=True)

for c_row, row_values in enumerate(ws_connect.iter_rows(min_row=3, max_col=5, values_only=True), start=3):
    dv_sub_a = DataValidation(type="list", formula1=f'=INDIRECT(B{c_row})', allow_blank=True, showErrorMessage=False)
    ws_connect.add_data_validation(dv_sub_a)
    dv_sub_a.add(f'A{c_row}')
    
    dv_sub_b = DataValidation(type="list", formula1=f'=INDIRECT(D{c_row})', allow_blank=True, showErrorMessage=False)
    ws_connect.add_data_validation(dv_sub_b)
    dv_sub_b.add(f'C{c_row}')
    
    ws_connect.add_data_validation(dv_main)
    dv_main.add(f'B{c_row}')
    dv_main.add(f'D{c_row}')
```


