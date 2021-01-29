## Install

```
brew install libusb
```

```shell
sudo pip3 install pyusb
```

```python
import usb.core
import usb.util

devices = usb.core.find(find_all=True)
for dev in devices:
    print(dev.get_active_configuration())
```