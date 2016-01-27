Welcome to the chakraos-ccr-my-contrib wiki!


generate gox man page
```
help2man --output gox.1 --name gox --section 1 --no-info --version-string 0.3.0 --no-discard-stderr gox
gzip --best gox.1
```