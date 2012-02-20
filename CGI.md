## SUID scripts

```bash
echo "int main(int argc, char** argv) { execv(\"myscript\", argv); }" | gcc -xc -o mysuid  -
```