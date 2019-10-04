```
sudo pip install pytest pylama
```

```python
# content of test_expectation.py
import pytest


@pytest.fixture
def smtp_connection():
   import smtplib
   return smtplib.SMTP("smtp.gmail.com", 587, timeout=5)

@pytest.mark.parametrize("test_input,expected", [("3+5", 8), ("2+4", 6), ("6*9", 54)])
def test_eval(smtp_connection, test_input, expected):
        assert eval(test_input) == expected
```

```
pytest
pylama
```