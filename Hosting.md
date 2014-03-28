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
        location @uwsgi {
                include uwsgi_params;
                uwsgi_pass unix:///tmp/uwsgi.sock;
        }


        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ @uwsgi;
                # Uncomment to enable naxsi on this location
                # include /etc/nginx/naxsi.rules
        }
```