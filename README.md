# KBC_8042

VHDL implementation of the legacy PC/AT Intel 8042 PS/2 Keyboard controller. Currently keyboard only (no aux port).

The controller has not been tested very extensively yet, so expect bugs and issues. I tested this design in my other project, [M8SBC-486](https://github.com/maniekx86/M8SBC-486) with an Xilinx Spartan II FPGA. It works well with real-mode operating systems that with a proper BIOS implementation and under Linux 2.2.

<img title="" src="img/kbc_8042_m8sbc.jpg" alt="m8sbc-486">

## Architecture

<img title="" src="img/kbc_8042.png" alt="kbc 8042 diagram">

The design is split into two asynchronous clock domains:

1. Host interface (fast domain): Designed to run at 8 MHz or higher. It handles CPU read/write cycles, status flags and data buffering.
2. PS/2 interface (slow domain): Runs at a fixed 1.19 MHz (14.318 MHz / 12, reused clock from the standard PC clocked PIT). Handles the physical PS/2 serial protocol.

Note about the clocks: the entire controller can operate at a slower clock speed than specified above, but remember to update the constant values in the source code and ensure that the host interface (fast domain) operates at a speed of at least 5 to 8 times faster than the PS/2 interface.

Data crossing between these domains is protected by handshaking synchronisers (crossing domain flags in the source)

## Features

- Partially implemented 8042 command set:
  - 0x20 / 0x60: Read/Write Configuration Byte
  - 0xAA: Test Controller
  - 0xAB: Test PS/2 Port
  - 0xAD / 0xAE: Disable/Enable PS/2 Port
  - 0xD0 / 0xD1: Read/Write Output Port
  - 0xFE: Pulse CPU Reset line
- Scancode translation
- Timeout, parity and ACK handling (device to host and host to device)
- Interrupt generation
- A20 Gate control and output
- Reset pulse generation

### Currently omitted features

- 4, 6 and 7 bits of PS/2 Controller Output Port

## Integration and usage

### Clock and Reset

- CLK: Host CPU clock (8 MHz minimum)
- CLK_1_1931M: Fixed 1.19 MHz clock required for internal PS/2 timing delays
- RST_n: Asynchronous active-low reset

### CPU Interface

- CS_n, RD_n, WR_n: Standard active-low asynchronous bus control signals.
- A2: Maps to the 8042 C/D pin (0 = Port 0x60, 1 = Port 0x64).
- DATA_IN / DATA_OUT: 8-bit data buses.

### PS/2 open-collector interface

The PS/2 bus requires open-collector (tri-state) logic. Do not drive the physical FPGA pins with logic 1. The core outputs 0 to pull the line low, and 1 when the line should float.

You must wrap the outputs at your top-level module like this:

```vhdl
PS2_CLK <= '0' WHEN PS2_CLK_OUT = '0' ELSE 'Z';
PS2_DAT <= '0' WHEN PS2_DAT_OUT = '0' ELSE 'Z';
```

### System Outputs

- IRQ1: Active-high keyboard interrupt, gated by the configuration register (bit 0).
- A20_GATE: System A20 line control (bit 1 of Output Port).
- CPU_RESET_n: Active-low system reset output (bit 0 of Output port and pulse reset command).

## TODO / Known Limitations

- TODO: Mouse support.
- TODO: make Self-Test commands actually testing the controller and PS/2 lines.
- Pause Break / Print Scr / Sys Rq keys (multi sequence) aren't yet supported.

## License

This project is licensed under the MIT licence. I would be very grateful if you could include me in the credits if you use it.






