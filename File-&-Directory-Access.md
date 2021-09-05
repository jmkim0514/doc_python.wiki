### File Read

```python
fp = open(file_path, 'r')

for line in fp.readlines():
    line = line.strip()
```

### File Write
```python
fp = open(file_path, 'w')
fp.write(string)
fp.close()
```

