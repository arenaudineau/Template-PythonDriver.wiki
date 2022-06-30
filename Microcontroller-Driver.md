## Import
```python
from {template} import mcd
```
If any error occur, please refer to [Home](Home).

## Initialization
```python
m = mcd.MCDriver()
```

Several errors may occur:

#### Microcontroller not found
```
Exception: µc not found, please verify its connection or specify its PID
```

Make sure the microcontroller is connected. There are two USB port on the board:
* `PWR` is used to power and program it and is NOT used by the driver, it may be connected to the PC the driver is run from, or another one ;
* `USER` is used for serial communication and IS used by the driver, it must be connected to the PC the driver is run from ;

By default, the driver is looking for a USB device with a Product IDentifier (`PID`): `22336`.  
For some reason the board may not have this one. You can either change it by reprogramming the microcontroller (in STM32Cube, in the project, `ioc` file, search for `USB_DEVICE` on the left panel, go down, `Device Descriptor` panel, `PID (Product IDentifier)`) or provide it to the driver:   
`mcd.MCDriver.print_ports()` will show every device connected and its associated PID. (⚠️ This is NOT `STMicroelectronics STLink Virtual COM Port`)

You can then use:
```python
m = mcd.MCDriver(pid={correct_pid})
```

#### Microcontroller port already open
```
serial.serialutil.SerialException: could not open port '{PORT}': PermissionError(13, 'Access is denied.', None, 5)
```

The serial connection is already opened somewhere else, check if there are no other instance of MCDriver running (for example in another Jupyter Notebook ; you may want to interrupt/restart the kernel)

#### Lost microcontroller connection
```
serial.serialutil.SerialException: WriteFile failed (PermissionError(13, 'The device does not recognize the command.', None, 22))
```
This error will not happen right after the initialization but can appear when using it. It means the USB cable have been plugged out or that the connection has timed out.

## Usage

This driver is designed to be a generic interface between the microcontroller that will control the chip to test, and Python. Therefore each of its components are made to be extended very easily.   

Every Python enumerations (in `{template}/mcd.py`) used in the driver must exactly match the ones on the µc.  
The Python script ̀gen_enums.py` in `utils` serves this purpose:
```bash
python utils/gen_enums.py {path_to_stm32cube_project} {template}
```
It will generate the Python match of C enums/flags into `{template}/mcd.py`, between the comments `# C enums and flags` and `# END C enums and flags`.
You can also set the paths in your cloned script in order not to have to specify them every time.

The main one is the commands (`CMD`) enum which are the instructions programmed on the microcontroller itself:
```python
class CMD(IntEnum):
  SET_SR     = 0
  FILL_SRs   = en_auto() # Will return the next enum val, i.e. 1
  SET_CS     = en_auto() # 2
  SET_ADR_R  = en_auto() # 3
  SET_ADR_C  = en_auto() # etc...

  GET_CTL    = en_auto()

  CLK        = en_auto()
  CLK_SR     = en_auto()
  CLK_XNOR   = en_auto()

  ACK_MODE   = en_auto()

  DEBUG_ECHO = en_auto()
  DEBUG_LED  = en_auto()
```

For any item of this enumeration, `MCDriver` will generate a function of the exact same name, in lower case (e.g. `MCDriver.set_adr_c` for `CMD.SET_ADR_C`) taking any argument(s) (no verification is done, it is up to the user to respect the commands reference) and may return a value.

The parameters can either be integers - that will be converted into little-endian bytes (Least Significant Bit at the beginning) using the function `mcd.as_bytes({int_param})` - or directly raw [bytes](https://docs.python.org/3/library/stdtypes.html#bytes).  
The return value (if there is one) is a (an array of) byte(s), the endianness is µc-implementation-defined (refer to the reference again) but may be converted to integer afterward when they are little-endian bytes with `mcd.as_int({little_endian_bytes})`.

Whether the command will return a value or not depend on the nature of it:
<p align="center">
<img src="https://user-images.githubusercontent.com/107047769/175062085-29591154-8803-4954-a635-6514407845e9.png" alt="Commands type" />
</p>

A command that returns something is called a `function` command, one that does not is called a `procedure` command. For the MCDriver to know what type the command is, one must add the `procedure` commands to the `ACK` flag:
```python
class ACK(IntFlag):
  NONE      = 0x00
  SET_SR    = en_auto() # For a flag, the next values are 1, 2, 4, 8, 16, ...
  FILL_SRs  = en_auto()
  SET_CS    = en_auto()
  SET_ADR_R = en_auto()
  SET_ADR_C = en_auto()
  CLK       = en_auto()
  CLK_SR    = en_auto()
  CLK_XNOR  = en_auto()
```

> ⚠️ There is a TODO: for now, the max count of `procedure` command is 7 because the ACK is coded on 8 bits

If a command is defined as a `function` (i.e. *not* defined as a `procedure`), calling it will block until Python actually receive the return value from the microcontroller.  
If a command is defined as a `procedure`, calling it will block until Python receive an ACKnowledgment if it has been asked for, and wont block otherwise.

`ACK`s are messages sent from the microcontroller to Python to *acknowledge* the complete execution of the procedure, in order not to call another one before the µc can handle it.

By default, ACK is not asked for any command. To change this setting, you must use the command `ACK_MODE`:
```python
m.ack_mode(mcd.ACK.SET_SR | mcd.ACK.FILL_SRs) # Will now ask ACKs for the cmds SET_SR and FILL_SRs
m.ack_mode(mcd.ACK_ALL) # Will now ask ACKs for every cmds
m.ack_mode(mcd.ACK_NONE) # Will now never ask for ACKs
```

> ℹ️ `ACK_MODE` will itself send an ACK if and only if its parameter is *not* mcd.ACK_NONE. It is all handled by the driver.

