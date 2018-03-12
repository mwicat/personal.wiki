## Curl with headers

```
curl --header "X-MyHeader: 123" www.google.com
```

## Simple server WSGI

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

## Simple server HTTP/1.0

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

    def do_GET(self):
        request_path = self.path

        print 'GET: ', request_path
        print '>>>'
        print(request_path)
        print(self.headers)
        print '<<<'

        self.send_response(200)
        self.send_header("Set-Cookie", "foo=bar")

    def do_POST(self):
        request_path = self.path

        print 'POST: ', request_path
        print '>>>'

        request_headers = self.headers
        content_length = request_headers.getheaders('content-length')
        length = int(content_length[0]) if content_length else 0

        print(request_headers)
        data = self.rfile.read(length)
        print repr(data)

        print '<<<'

        self.send_response(200)

SocketServer.TCPServer.allow_reuse_address = True
httpd = SocketServer.TCPServer(("", PORT), MyHandler)

print "serving at port", PORT
httpd.serve_forever()
```