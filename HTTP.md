## Curl with headers

```
curl --header "X-MyHeader: 123" www.google.com
```

## Simple server

```sudo pip install flask```

```python
from flask import Flask
app = Flask(__name__)


@app.route('/')
def hello():
    return "Hello World!"

if __name__ == '__main__':
    app.run()
```

## Simple server raw

```python
import SimpleHTTPServer
import SocketServer

PORT = 9999


class MyHandler(SimpleHTTPServer.SimpleHTTPRequestHandler):

    def handle(self):
        print 'new connection from', self.client_address
        return SimpleHTTPServer.SimpleHTTPRequestHandler.handle(self)

    def finish(self):
        print 'closed connection from', self.client_address
        print
        return SimpleHTTPServer.SimpleHTTPRequestHandler.finish(self)


SocketServer.TCPServer.allow_reuse_address = True
httpd = SocketServer.TCPServer(("", PORT), MyHandler)

print "serving at port", PORT
httpd.serve_forever()
```