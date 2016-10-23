*. How to compile micropython for WiFiModule (NodeMCU)

0. install cross compiler <br>
  Please follow the https://github.com/pfalcon/esp-open-sdk page to install cross compiler.
1. download from micropython github <br>
 $ git clone https://github.com/micropython/micropython.git
2. $ cd micropython
3. $ git submodule update --init
4. $ make -C mpy-cross
5. $ cd micropython/esp8266
6. $ make axtls
7. $ make

***

*. How to compile micropython for BaseStation (STM32M4F Discovery)

0. install cross compiler <br>
  Please follow the http://gnuarmeclipse.github.io/toolchain/install page to install cross compiler.
1. download from micropython github <br>
 $ git clone https://github.com/micropython/micropython.git
2. $ cd micropython
3. $ git submodule update --init
4. $ make -C mpy-cross
5. $ cd micropython/esp8266
6. $ make axtls
7. $ make BOARD=STM32F4DISC