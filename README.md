# bxCAN in normal mode: send a frame every second

CAN1 on a real bus with other nodes. After the user button is pressed, the board sends a one-byte frame every
second and toggles the green LED with each one. Frames from other nodes arrive through the RX FIFO 0 interrupt.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| CAN | CAN1, normal mode, 1 Mbit/s (42 MHz APB1, prescaler 3, 1 + 11 + 2 time quanta) |
| Pins | PB8 CAN1_RX, PB9 CAN1_TX, PA0 user button, PD12 green LED |
| Timer | TIM9, 1 Hz (prescaler 16799, period 9999 at 168 MHz) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

- Start-up configures filter bank 0 to accept every ID, enables the TX-mailbox-empty, RX-FIFO-0 and bus-off
  interrupts, and starts CAN1.
- The button interrupt (EXTI0) starts TIM9. Each TIM9 period sends a frame with standard ID 0x65D and one data
  byte that counts 1, 2, 3, 4, 1, … and toggles PD12.
- `HAL_CAN_RxFifo0MsgPendingCallback()` reads each received frame into `rec_msg`.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect PB8/PB9 to a CAN transceiver (for example a TJA1050 or SN65HVD230 module) and join it to a bus with
   at least one other node at 1 Mbit/s, with 120 Ω termination at both ends. In normal mode a frame needs an
   acknowledgement from another node.
3. Build, flash, press the blue button, and watch the green LED and the other node.
