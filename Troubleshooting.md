## Build issues

### Message: ld.exe: unrecognised emulation mode: cpu=cortex-m3

Try to specify
```    
cpp.linkerName: "g++"
cpp.linkerMode: "manual"
```

## Windows debug issues
### Using st-util message: Wrong size 0xzx.

Try to build and use recent st-util. [Details.](https://github.com/texane/stlink/commit/78ced6a325b174626959baef6e3b014e72cfcf0e)

### Message: No executable has been specified and target does not support determining executable automatically. Try using the "file" command.

Build directory name and configuration name should not contain non-ASCII symbols.

### How to specify python variables (Message: GDB terminated unexpectedly (code 1))

Write file named arm-none-eabi-gdb-py.bat and use as debugger:
```
set PYTHONPATH=D:\Python27\Lib
set PYTHONHOME=D:\Python27

"C:\Program Files (x86)\GNU Tools ARM Embedded\7 2018-q2-update\bin\arm-none-eabi-gdb-py.exe" %*
```
