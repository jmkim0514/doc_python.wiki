## Drop Down 목록 생성
* port와 busif 을 drop down 목록을 구분하개 위해 아래 Category 로 분류
  * busif 의 master(mst), slave (slv) 목록
  * port 의 input(in), output(out), inout(inout) 목록
```python
inst_list = [info['instance_name'] for info in file_list]
options = ",".join(inst_list)
# option = "u_mst0, u_mst1 ... " 드롭다운 목록
port_categories = {'mst': 1, 'slv': 2, 'in': 3, 'out': 4, 'inout': 5}
```

## Drop Down 목록 등록
* 드롭다운 목록(데이터 유효성 검사)을 생성하고 시트에 등록
* 기본 Data Validation 세팅
  * type="list" : 셀을 클릭했을 때 나타나는 드롭다운 목록 형태 설정
  * formula1=f'"{options}"' : 드롭다운 목록에 들어갈 실제 선택지를 지정
  * allow_blank=True : 사용자가 드롭다운에서 아무것도 선택하지 않고 셀을 빈칸으로 두는 것을 허용
  * showErrorMessage=False : 사용자가 드롭다운 목록에 없는 임의의 값을 직접 타이핑 해도 에러처리 무시함
* add_data_validation : 완성된 드롭다운 설정(dv_inst)을 현재 작업 중인 엑셀 시트(ws)에 공식적으로 추가(등록)
* 이 과정을 거쳐야 엑셀 파일이 저장될 때 유효성 검사 규칙이 함께 저장
```python
ws = create_sheet_with_title(wb, instname)  # sheet 생성
dv_inst = DataValidation(type="list", formula1=f'"{options}"', allow_blank=True, showErrorMessage=False)
ws.add_data_validation(dv_inst)
```


## Named Ranges 생성

* 아래 코드는 $config 시트에 in/out/inout/mst/slv으로 분류한 data가 저장된 $config 시트를 사용하여 이름표를 붙이는 코드
* add_defined_name 으로 Name(u_mst_0_in )에 Range('$config'!$A$2:$A$10) 범위 주소를 등록한다.

```python
def add_defined_name(wb, name, attr_text):
    new_range = DefinedName(name, attr_text=attr_text)
    try:
        wb.defined_names.add(new_range)
    except AttributeError:
        wb.defined_names.append(new_range)

# Named Ranges for $config sheet
# - category (u_mst_0_in, u_mst_0_out, ...) 에 대한 named range 설정
for cat, offset in port_categories.items():
    if cfg_rows[cat] > 2:        # 해당 카테코기에 단 한개라도 존재하면 2 이상이 됨
        # col 숫자를 알파벳으로 변경 1 -> A
        col_letter = get_column_letter(base_col + offset) 
        # 엑셀의 절대 참조 주소 포맷(예: '$config'!$A$2:$A$10)
        range_text = f"'{config_ws.title}'!${col_letter}$2:${col_letter}${cfg_rows[cat]-1}"
        add_defined_name(wb, f"{instname}_{cat}", range_text)

# Named Ranges for instance sheet
# - instance (u_mst_0, u_mst_1, ...) 에 대한 named range 설정
range_target = f"'{instname}'!$B$2:$B${row-1}" if openpyxl_version >= (3, 1) else f"$B$2:$B${row-1}"
if openpyxl_version >= (3, 1):
    add_defined_name(wb, instname, range_target)
else:
    wb.create_named_range(instname, ws, range_target)
```

* 아래는 엑셀의 Name Range
  * 엑셀의 "수식" -> "이름 관리자"  메뉴에 들어갔을 때 보이는 목록들을 파이썬으로 자동 생성
  * 역할: 포트 방향(in, out)이나 버스 타입(mst, slv)별로 정리된 목록에 이름을 붙여줍니다.

```text
u_mst_0       {i_clk, i_rstn, mi0_wdata, apb2.mst&._ex0_$, ...} // all signal list
u_mst_0_in    {i_clk, i_rstn, } // input signal list
u_mst_0_out   {mi0_wdata, .. }  // output signal list
u_mst_0_mst   {apb2.mst$._ex0_$, ...} // master busif list
u_mst_0_out   {apb2.slv$._ex0_$, ...} // slave busif list
```

## $connection 시트에 INDIRECT drop down 작성
* B/D열 : dv_main 에 instance list
* A/C열 : A열을 클릭했을 때 나올 목록(dv_sub_a)의 규칙을 =INDIRECT(B3)로 설정합니다.
  * 사용자가 B3 셀에서 "u_mst_0"를 선택하면 엑셀의 INDIRECT 함수가 작동하여, 앞서 2단계에서 만들어둔 u_mst_0라는 이름표를 가진 범위 목록을 찾아옴
  * 결과적으로 A열의 드롭다운에는 "u_mst_0"에 속한 포트들만 선택지로 나타나게 됩니다.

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


