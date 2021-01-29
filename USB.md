## Install

```
brew install libusb
```

```shell
sudo pip3 install pyusb
```

```python
import usb
from usb.util import get_string

dev = usb.core.find(find_all=True)
for d in dev:
    print(get_string(d,128,d.iManufacturer))
    print(get_string(d,128,d.iProduct))
    print((d.idProduct,d.idVendor))
```