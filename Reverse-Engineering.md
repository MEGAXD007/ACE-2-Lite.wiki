Documentation of the steps taken to reverse engineer the protocol.

# Pinout
The Anycubic printers and the ACE use an Molex Micro-Fit connector. 4-pin for the printer side and 6-pin for the ACE side. Only the 4-pin is required to connect to the printer. On the PC side, a regular USB-2.0 connector is used.
## Molex Micro-Fit (Printer side)
<img width="210" height="247" alt="image" src="https://github.com/user-attachments/assets/8f04b95e-912c-4c84-8096-15862f5b425d" />

* 1 - None (VCC, not required to work, ACE provides it's own power)
* 2 - Ground
* 3 - D-
* 4 - D+

Taken from [DuckACE](https://github.com/utkabobr/DuckACE)


## USB Connection (PC side)
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/87215d1b-a950-4202-a9ae-a7ee05e3f91a" />

# Software
