## parallel command

``cat urls.lst | parallel -j100 wget {}``

## parallel scp

``parallel-scp -r -h ~/hosts/hosts.txt foo.txt /home/irb2/foo.txt``

## parallel ssh

``parallel-ssh -P -h all_hosts grep test_host '/etc/apache2/sites-enabled/*'``

``parallel -k echo ssh -n {} hostname ::: host{1..4}``

``parallel-ssh -P -h hosts.lst hostname``

``parallel-ssh -o results -H host1 -H host2 hostname``

``parallel --tagstring {} -k ssh -n {} hostname ::: host{1..4}``

``cat hosts | parallel --files --results outdir ssh -n {} 'cat /var/log/* | gzip'``

## parallel sniff

``parallel-ssh -h hosts -o results tcpdump -i any -s 0 -U -n -w - 'tcp port 80'``

## rsync from

``cat hosts | parallel rsync -avz '{}:/var/log/apache2/other_vhosts_access.log*' {}/``

## rsync to

``cat hosts | parallel rsync -avz src {}:dest``

## python parallel map

```python
from multiprocessing import Pool


pool_size = 100
pool = Pool(processes=pool_size)

lst = range(10)

def f(x):
    return x*2

for i, result in enumerate(pool.imap_unordered(count, lst)):
    print('%d/%d' % (i, len(lst)))
```

## python parallel apply

```python
from multiprocessing import Pool


pool_size = 100
pool = Pool(processes=pool_size)

lst = range(10)

def f(x):
    return x*2

def callback(result):
    print('finished')


x = 10
pool.apply_async(f, x, {}, callback)
```