## Reload

``/etc/init.d/apache2/reload``

## Grep for errors

``awk '($9 !~ /200/) { print $9, $7 }'``

### Grep accessed resources

``awk '{print $7}' < access.log``