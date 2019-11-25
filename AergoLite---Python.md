Here are the instructions for using AergoLite on Python.

First you need to install AergoLite on your computer.

Then follow the instructions for your platform:

## Linux

There are mainly 2 options to make Python use the modified SQLite library containing AergoLite:

### A. Use the LD_LIBRARY_PATH when running your application

```
LD_LIBRARY_PATH=/usr/local/lib/aergolite python app.py
```

### B. Set the rpath in the wrapper library

For this we need patchelf:

```
git clone https://github.com/NixOS/patchelf
cd patchelf
./bootstrap.sh
./configure
make
sudo make install
```

To set the rpath in the wrapper library:

```
patchelf --set-rpath /usr/local/lib/aergolite /usr/lib/python2.7/lib-dynload/_sqlite3.so
```

To check if it was successful:

```
objdump -p /usr/lib/python2.7/lib-dynload/_sqlite3.so | grep RPATH
```


## Mac

Change the SQLite library path in the wrapper:

```
sudo install_name_tool -change /usr/lib/libsqlite3.dylib /usr/local/lib/aergolite/libsqlite3.dylib /usr/lib/python2.7/lib-dynload/_sqlite3.so
```

Or:

```
sudo install_name_tool -change /usr/lib/libsqlite3.dylib /usr/local/lib/libaergolite.dylib /usr/lib/python2.7/lib-dynload/_sqlite3.so
```

To check if it worked:

```
otool -L /usr/lib/python2.7/lib-dynload/_sqlite3.so
```


## Windows

Replace the `sqlite3.dll` file in the folder `\Python\DLLs` with the one containing AergoLite.


## Usage

Then we can use the sqlite3 module normally, passing a URI in the place of the filename.

Example code:

```python
import sqlite3
conn = sqlite3.connect('file:data.db?blockchain=on&discovery=tcp://ip_address:port')
```
