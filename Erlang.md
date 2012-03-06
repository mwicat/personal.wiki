## Erlang startup

~/.erlang

```erlang
%toolbar:start(),
code:load_abs(os:getenv("HOME") ++ "/erl/user_default").
```

## Debian build deps

build-essential wx-common wx2.8-headers libwxgtk2.8-dev unixodbc-dev libncurses-dev fop freeglut3-dev flex bison perl5 libsctp-dev libcrypto-dev libssl-dev

## From source

wget https://github.com/downloads/basho/rebar/rebar
chmod a+x rebar

git clone https://github.com/spawngrid/kerl.git
git clone https://github.com/agner/agner.git

sudo apt-get build-dep erlang

build-essential wx-common wx2.8-headers libwxgtk2.8-dev unixodbc-dev libncurses-dev fop freeglut3-dev flex bison perl5 libsctp-dev libcrypto-dev libssl-dev

KERL_CONFIGURE_OPTIONS="—enable-dynamic-ssl-lib" ./kerl build R14B02 r14b02

./kerl build R14B04 r14b04
mkdir ~/erl; cd ~/erl; kerl install r14b04 r14b04

. /home/mwicat/erl/r14b04/activate

## Mnesia

### Open DB

``-s mnesia -mnesia dir '"MNESIA_DIR"'``

### Select all rows

``mnesia:sync_dirty(fun()-> qlc:e(mnesia:table(session)) end).``
