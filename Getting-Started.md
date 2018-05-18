αTorrent has these dependencies:
- OpenSSL
- Boost
- Glog

Once you have installed all of them, you can simply run 
```
make
```

in the main directory, and then the executable `atorrent-cli` should be created.



### Installing dependencies on OS X systems

OpenSSL
```bash
brew install openssl
cd /usr/local/include
ln -s ../opt/openssl/include/openssl .
```

Boost
```bash
brew install boost
```

Glog
```bash
brew install glog
```