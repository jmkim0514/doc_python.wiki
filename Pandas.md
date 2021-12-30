## rol, col 개수 세기

Func|DataFrame| Series
:-|:-|:-
행 개수 세기|len(df) <br>df.shape[0] <br>len(df.index) |len(s) <br>s.size <br>s.index
열 개수 세기|df.shape[1] <br>len(df.columns) |N/A
Null 값이 아닌 행 개수 |df.count() |s.count()
그룹 별 행 개수 |df.groupby(...).size() |s.groupby(...).size()
그룹 별 Null 값이 아닌<br> 행개수 |df.groupby(...).count() |s.groupby(...).count()

