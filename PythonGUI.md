```
brew install pyqt5
```

```
sudo apt install python-pyqt5
```

```python
from PyQt5.QtCore import Qt, pyqtSlot
from PyQt5.QtWidgets import QApplication, QWidget, QPushButton, QVBoxLayout
from PyQt5 import QtGui


@pyqtSlot()
def on_click(btn):
    print('PyQt5 button click')


app = QApplication([])
window = QWidget()
window.setWindowFlags(Qt.WindowStaysOnTopHint)
layout = QVBoxLayout()

button_up = QPushButton('Transpose Up')
button_up.setIcon(QtGui.QIcon('up.png'))
button_up.clicked.connect(on_click)

button_down = QPushButton('Transpose Down')
button_down.setIcon(QtGui.QIcon('down.png'))

layout.addWidget(button_up)
layout.addWidget(button_down)


window.setLayout(layout)
window.show()
app.exec_()
```