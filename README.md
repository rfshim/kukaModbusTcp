# KUKA KRL Modbus TCP Client Library (via EthernetKRL)

This library provides a native KRL implementation of a Modbus TCP Client without requiring the official `KUKA.Modbus TCP` tech package. It utilizes the standard **KUKA.EthernetKRL (EKI)** add-on to transmit and receive raw Modbus TCP binary packets.

## Features Supported
- **Function 3**: Read Holding Registers
- **Function 6**: Write Single Register

Because Modbus TCP packets for these functions are exactly 12 bytes long, the library relies on a simple, fixed-size sending architecture that is highly robust in KRL without complex string manipulations.

## Installation

1. Ensure **KUKA.EthernetKRL** is installed on your robot controller.
2. Copy `modbus_eki.xml` to `C:\KRC\ROBOTER\Config\User\Common\EthernetKRL\` on the robot controller.
3. Open `modbus_eki.xml` and modify the `<IP>` tag to point to your target Modbus TCP Server (e.g. PLC, Vision Sensor).
4. Copy `modbus_tcp_lib.src` and `modbus_tcp_lib.dat` to your robot's program directory (e.g. `KRC:\R1\Program\`).
5. Copy `modbus_example.src` and `modbus_example.dat` to the same directory to view the usage.

## How It Works
Modbus TCP doesn't use XML; it's a completely binary protocol. This library utilizes the `<RAW>` XML capability of EthernetKRL.
1. The KUKA robot prepares a 12-int array representing the Modbus Application Protocol (MBAP) header and the Protocol Data Unit (PDU).
2. The KRL program uses `EKI_SetIntArray` to write the bytes into the buffer and `EKI_Send` to transmit the packet.
3. The KRL program uses a polling loop with `EKI_GetIntArray` to wait for the Modbus TCP Server's response block and parses the received bytes.

## Example Usage

```krl
DECL BOOL success
DECL INT myRegs[10]

; 1. Connect
MbConnect()

; 2. Write value 5555 to Register Address 20
MbWriteSingleReg(20, 5555, success)

; 3. Read 3 registers starting from Address 20
MbReadHoldingRegs(20, 3, myRegs[], success)
; myRegs[1] contains Register 20
; myRegs[2] contains Register 21
; myRegs[3] contains Register 22

; 4. Disconnect
MbDisconnect()
```

## Modifying timeouts
By default, the library polls for a response for ~2 seconds.
In `modbus_tcp_lib.src`, the polling loop is defined by:
```krl
WHILE (waitTime < 200)
    WAIT SEC 0.01
```
You can increase or decrease `200` to change the timeout duration based on your server's response time and the robot's IPO cycle time.
