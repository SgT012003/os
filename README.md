# Compile the C program

## Generate Assembly
```bash
    gcc -S -g -O0 -fverbose-asm hello.c -o hello.asm
```

## Create the object file
```bash    
    gcc -c -g hello.c -o hello.o
```

## Link the object file to create the executable
```bash
    gcc hello.o -o hello.exe
```

## Call executable througth the os runner
```bash
hello.exe
```
