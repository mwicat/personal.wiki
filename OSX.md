## Install homebrew

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

.bashrc:

```
export HOMEBREW_NO_AUTO_UPDATE=1
```

## Install python

```
brew install python@2
```

.bash_profile:

```
export PATH="/usr/local/opt/python@2/bin:$PATH"
```

## Install XCode

``xcode-select --install``

## Bootstrap

``brew install ffmpeg gnu-sed parallel wine p7zip wget htop``

## Locate

``sudo ln -s /usr/libexec/locate.updatedb /usr/local/bin/updatedb``

## Soundflower

```bash
brew install switchaudio-osx
SwitchAudioSource -t output -s 'Soundflower (2ch)'
SwitchAudioSource -t output -s 'Scarlett 2i4 USB'
```

## Open terminal here

1.  System Preferences > Keyboard > Shortcuts > Services
1.  Enable New Terminal at Folder.

## cluster ssh

```
brew install csshx
```

## Disk usage

```
daisydisk.app
```

## Apps

```
brew tap homebrew/cask
brew cask install meld
```

## Extract pkg

```
pkgutil --expand file.pkg out_dir
```