dict.get("key_name")
- key 가 있는지 확인한다. 있으면 True


```python
for k, v in dict_json["pin"].items():
    if v.get("clock"): print (v["clock"])
    else             : print ("False")
```