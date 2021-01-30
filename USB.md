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
    print(f'{dev.manufacturer} - {dev.product}')
    print(dev.get_active_configuration())
    print('\n\n')
```