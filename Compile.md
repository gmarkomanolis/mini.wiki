The compiling of the Mini tool is really simple.

*  gcc -Wall -fPIC -c mini.c
*  gcc -shared -Wl,-soname,libmini.so.1 -o libmini.so.1.0 mini.o

No you sould [link this library to your application](https://github.com/gmarkomanolis/mini/wiki/_new?wiki[name]=Link%20to%20your%20applications)