## Installation verification
By following the quick installation guide from README, you should be able to import the library wherever you want:
```python
import {template}
```

Several errors can show up:

#### Missing {template}
```
ModuleNotFoundError: No module named '{template}'
```
The library has not been correctly installed. [...]

#### Missing B1530driver
```
ModuleNotFoundError: Failed to import B1530driver. Please make sure that the B1530driver files are in 'extlibs/B1530Driver'.
```

The two licenced files `B1530driver.py` and `B1530ErrorModule.py` are missing, you must provide them in `{template}/extlibs/B1530Driver`, aside the `DRIVER_SCRIPTS_HERE` file.

#### Missing wgfmu DLL
```
error occurs with wgfmu.dll
```

`wgfmu.dll` failed to load, it must be in `C:\B1530A_InstLib\`. Alternatively, modify its path in `{template}/extlibs/B1530Driver/B1530driver.py` with the variable `wgfmu_link`. If it still fails to load, then ¯\\\_(ツ)\_/¯

## Usage
Please refer to the (B1530Lib wiki)[B1530Lib] or (Microcontroller Driver wiki)[Microcontroller-Driver].