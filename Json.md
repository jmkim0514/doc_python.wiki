# JSON
- JSON : JavaScript Object Notation

### JSON 파일 읽기
- json_file_path : Read file name
- dict_json : 읽어온 dict

```python
folder = "./input/"
json_file_path = folder + "test.json"

with open (json_file_path, 'r') as f:
    dict_json = json.load(f)
```

### JSON 파일 쓰기
- json_file_path : Write file name
- dict_json : Write 하려고 하는 dict format
```python
folder = "./output/"
json_file_path = folder + "test.json"

with open(json_file_path, 'w', encoding='utf-8') as f:
    json.dump(dict_json, f, indent="\t")
```