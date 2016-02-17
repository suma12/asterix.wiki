Installation of Asterix
=======================
Asterix is written for Python 2.7, depends on PyCrypto and Pyscard packages, they shall be installed first.

## PyCrypto
provides RSA, (3)DES and AES cryptography functions. Source files are available on [its website](https://www.dlitz.net/software/pycrypto/), rpm/deb for linux are available as **python-crypto** package. Windows binaries are available at [voidspace](http://www.voidspace.org.uk/python/modules.shtml#pycrypto). Asterix is tested against PyCrypto 2.6.1.

## Pyscard
provides communication with a smartcard via PCSC reader. Source files are available on [github](https://github.com/LudovicRousseau/pyscard), rpm/deb for linux are available as **python-pyscard** package. It depends on **pcscd** package, however its installation is not forced.
Windows binaries are available at [AppVeyor](https://ci.appveyor.com/project/LudovicRousseau/pyscard), choose your platform and click to *Artifacts* to download .exe/.msi installer. Asterix is tested against Pyscard 1.6.16 or later.

## Asterix
Download release .zip (currently https://github.com/suma12/asterix/releases/download/v0.2/asterix-0.2.zip), unzip and run `python setup.py install` (with administrative privileges).

## Debian-based system (ubuntu)
Assert that `python --version` returns `Python 2.7.x`. Then run
```
sudo apt-get install pcscd python-pyscard python-crypto
wget https://github.com/suma12/asterix/releases/download/v0.2/asterix-0.2.zip
unzip asterix-0.2.zip
cd asterix-0.2
sudo python setup.py install
```
You may delete `asterix-0.2` directory.
