dict.get("key_name")
- key 가 있는지 확인한다.
- 해당 key_name 있으면 value를 return 하고 없으면 None을 Return 한다.

```python
for k, v in dict_json["pin"].items():
    if v.get("clock"): print (v["clock"])
    else             : print ("False")
```