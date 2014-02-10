The compiling of the Mini tool is really simple.

* gcc -Wall -fPIC -c mini.c
* gcc -shared -Wl,-soname -o libmini.so mini.o
* Copy the libmini.so file in the folder that you want this library to be located

No you sould [link this library to your application](https://github.com/gmarkomanolis/mini/wiki/Link-to-your-applications)