## select as insert

```bash
mysqldump -t mydb mytable --where="ID = 1" | grep ^INSERT
```