|Command|Argument|Done?|Full Name|Function|Example|Returns|
|---|---|---|---|---|---|---|	
|RID|N/A| No| Return ID | Returns the systems ID identifying what it is |RID\n|Power Board 1.0\r\n  |Power_Board\r\n    |
|CRx|1, 2, M, or S| No| Returns Current for Specified Branch (mA). | Returns the current from either battery**1**, battery**2**, **M**otors, or the **S**ystem |CR1\n|##\r\n  |
|CRA|N/A| No| Returns Current for all branches and battries (mA)| Returns the current from Battery 1, Battery 2, Motors, and System. Output syntax follows this order. 2 bytes per current| CRA\n| ########\r\n|
|VTx|1, or 2| No| Returns Specified Battery Voltage (mV). | Returns the voltage from either battery**1**, or battery**2**|VT2\n|##\r\n  |
|VTA|N/A| No| Returns all battery voltages (mV) | Return the voltage from Battery 1 and Battery 2. Output syntax follows this order. 2 bytes per voltage| VTA\n| ####\r\n|
|BPx|0 or 1| No| Bridge Parallel Batteries| Connects (1) or disconnects (0) the batteries in parallel. Returns ACK for success, and BAD for failure. |BP1\n| ACK\r\n|
|RBxyyy|x - M, S, or A. y - wait time in seconds| No| Reboot Subsystem| Power Cycles the specified subsystem (**M**otors, **S**ystem, or **A**ll). Waits for the specified timeout before turning back on. |RBM060\n (Waits one minute)| ACK\r\n|
|PxEx|First: M, S, 5, 9, or T. Second: 0 or 1| No| Power Motor/System Enable/Disable| Turns ON (1) or OFF (0) power to motors (M), system (S), 5V (5), 9V (9), or 12V (T). Returns ACK for success, or BAD for failure. |PME0\n| ACK\r\n|
|TMP|N/A| No| Return Temperature| Returns the reading from the temperature sensor  |TMP\n| ##\r\n|
|HUM|N/A| No| Return Humidity| Returns the reading from the humidity sensor  |HUM\n| ##\r\n|
|WTR|N/A| Returns non correct value | Return Water Sensor| Returns the reading from water sensor  |WTR\n| ##\r\n|
|WTH|N/A| Returns non correct value | Return Water Sensor in Human Readable Form| Returns the reading from water sensor in ascii  |WTH\n| aaaaa\r\n|
|PIN|N/A| No| Return Internal Pressure| Returns the reading from the internal/main housing pressure sensor  |PIN\n| ##\r\n|
|PEX|N/A| No| Return External Pressure (10^-2 psi)| Returns the reading from the external/water pressure sensor in |PEX\n| ##\r\n|

*All bytes are LSB*

'x' = Motor number (1 - 8)

'y' = Argument (one byte)

'd' = Direction (F or R)

'#' = One byte

'a' = byte returned in ascii format