## uWSGI

Setting up:

```
sudo apt-get install nginx uwsgi-plugin-python
```

Running:

```
sudo uwsgi --plugin=python --uid=www-data --gid=www-data -s /tmp/uwsgi.sock webnotify.views:app
```


/etc/nginx/sites-available/default:

```
server {
        server_name n.mwicat.com;

        location @uwsgi {
                include uwsgi_params;
                uwsgi_pass unix:///tmp/uwsgi.sock;
        }


        location / {
                try_files $uri $uri/ @uwsgi;
        }

}
```