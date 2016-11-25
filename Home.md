Welcome to the OBD2-Scantool wiki!

http://opengarages.org/index.php/Tools

找到一个Hack车辆资讯系统的网页
有兴趣的可以看看

PyOBD
PyOBD (http://www.obdtester.com/pyobd) also known as PyOBD2 and PyOBD-II (see Figure AB-1 and AB-2), is a Python module that communicates with ELM327 devices. It’s based on the PySerial library, and is designed to give you information on your OBD setup in a convenient interface. For a specific scan tool fork of PyOBD see Austin Murphy’s OBD2 ScanTool (https://github.com/AustinMurphy/OBD2-Scantool/) which is attempting to become a more complete open source solution for diagnostic trouble shooting.

Linux
Linux supports CAN drivers out of the box, and SocketCAN provides an easy netlink (Network card interface) experience when dealing with CAN. You can use its can-utils suite for a command line implementation, and as open source software it’s easy to extend functionality to other utilities. (See Chapter XX for more on SocketCAN.)

CANiBUS
CANiBUS (see Figure AB-3) is a web server written in Go by Open Garages to allow a room full of researchers to simultaneously work on the same vehicle, whether for instructional purposes or team reversing sessions. The Go language is portable to any OS, but you may have issues with low level drivers on certain platforms. For example, even if you're running CANiBUS on Linux you won’t be able to directly interact with SocketCAN, because Go doesn’t support the necessary socket flags to initialize the CAN interface. (This problem could be addressed by implementing SocketCANd but as of this writing, that feature has yet to be implemented.) CANiBUS does have a driver for ELM327 that supports generic sniffing. You can learn more about CANIBUS at http://wiki.hive13.org/view/CANiBUS and download the source from https://github.com/Hive13/CANiBUS

