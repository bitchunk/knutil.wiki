`TONORM(S)`

文字列からBOOL、NUMBER、NILに変換します。
当てはまらない場合は、引数をそのまま返します。

```
?tostr(tonorm('true'))..' : '..type(tonorm('true'))
# true boolean
```