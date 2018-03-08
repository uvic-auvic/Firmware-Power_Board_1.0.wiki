|Command|Argument|Done?|Full Name|Function|Example|Returns|
|---|---|---|---|---|---|---|	
|RID|N/A| No| Return ID | Returns the systems ID identifying what it is |RID\n|Power Board 1.0\r\n  |
|CRx|1, 2, M, or S| No| Returns Current for Specified Branch | Returns the current from either battery**1**, battery**2**, **M**otors, or the **S**ystem |CR1\n|##\r\n  |
|VTx|1, or 2| No| Returns Specified Battery Voltage | Returns the voltage from either battery**1**, or battery**2**|VT2\n|##\r\n  |
|BPBx|0 or 1| No| Bridge Parallel Batteries| Connects (1) or disconnects (0) the batteries in parallel. Returns ACK for success, and BAD for failure. |BPB1\n| ACK\r\n|
|PEX|N/A| No| Return External Pressure| Returns the reading from the external/water pressure sensor  |PEX\n| ##\r\n|
|TMP|N/A| No| Return Temperature| Returns the reading from the temperature sensor  |TMP\n| ##\r\n|
|HUM|N/A| No| Return Humidity| Returns the reading from the humidity sensor  |HUM\n| ##\r\n|
|WTR|N/A| No| Return Water Sensor| Returns the reading from water sensor  |WTR\n| ##\r\n|
|PIN|N/A| No| Return Internal Pressure| Returns the reading from the internal/main housing pressure sensor  |PIN\n| ##\r\n|
|PEX|N/A| No| Return External Pressure| Returns the reading from the external/water pressure sensor  |PEX\n| ##\r\n|


Note that "#" denotes a single byte