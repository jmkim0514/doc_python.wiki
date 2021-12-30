## rol, col 개수 세기

Func|DataFrame| Series
:-|:-|:-
행 개수 세기|len(df) <br>df.shape[0] <br>len(df.index) |len(s) <br>s.size <br>s.index
열 개수 세기|df.shape[1] <br>len(df.columns) |N/A
Null 값이 아닌 행 개수 |df.count() |s.count()
그룹 별 행 개수 |df.groupby(...).size() |s.groupby(...).size()
그룹 별 Null 값이 아닌 행개수 |df.groupby(...).count() |s.groupby(...).count()

## to_dict : DataFrame 을 dict로 변환

= |Name|Age|Course
:-|:---|:--|:-
0 |Jay |16 |BBA
1 |Jack|19 |BTech
2 |Mark|18 |BSc

```python
df = pd.DataFrame(['Jay',16,'BBA],['Jack',19,'BTech'],['Mark',18,'BSc']],
                  columns = ['Name','Age','Course'])
#--------------------------------
# to_dict()
#--------------------------------
df.to_dict()
>>> {{'Name'  : {0:'Jay', 1:'Jack' , 2:'Mark'),
>>>  {'Age'   : {0:16   , 1:19     , 2:18    ),
>>>  {'Course': {0:'BBA', 1:'BTech', 2:'BSc' )}

#--------------------------------
# to_dict('list')
#--------------------------------
df.to_dict('list')
>>> {'Name'  : ['Jay', 'Jack' , 'Mark'],
>>>  'Age'   : [16   , 19     , 18    ],
>>>  'Course': ['BBA', 'BTech', 'BSc' ]}

#--------------------------------
# records
#--------------------------------
df.to_dict('records')
>>> [{'Name':'Jay' , 'Age':16, 'Course':'BBA'  },
>>>  {'Name':'Jack', 'Age':19, 'Course':'BTech'},
>>>  {'Name':'Mark', 'Age':18, 'Course':'BSc'  }]

#--------------------------------
# index
#--------------------------------
df.to_dict('index')
>>> {0: {'Name':'Jay' , 'Age':16, 'Course':'BBA'  },
>>>  1: {'Name':'Jack', 'Age':19, 'Course':'BTech'},
>>>  2: {'Name':'Mark', 'Age':18, 'Course':'BSc'  }}

#--------------------------------
# T - (1)
#--------------------------------
df.set_index('Name').T.to_dict('list')
>>> {'Jay': [16, 'BBA'], 'Jack': [19, 'BTech'], 'Mark': [18, 'BSc']}
```
(1) 한 열의 요소를 키로 사용하고 다른 열의 요소를 값으로 사용하려면 필요한 열을 DataFrame의 인덱스로 만들고.T()함수를 사용하여 전치하면 가능합니다.




