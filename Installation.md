# Installation

## Linux
### Requirements

  * PHP >= 5.3 with header files
  * GCC compiler
  * Crypto++ library >= 5.6.1
  * Python >= 2.7

```sh
# Ubuntu/Debian
sudo apt-get install php5-dev libcrypto++-dev python build-essential

# ArchLinux
sudo pacman -S php5 crypto++ python base-devel
```

### Compilation

```sh
git clone --depth=1 https://github.com/samleybrize/php-cryptopp.git
cd php-cryptopp
phpize
./configure --enable-cryptopp
make
sudo make install
```

Now you can execute the following commands to enable the extension:
```sh
# Ubuntu/Debian
echo 'extension=cryptopp.so' > /etc/php5/mods-available/cryptopp.ini
php5enmod cryptopp

# ArchLinux
echo 'extension=cryptopp.so' > /etc/php/conf.d/cryptopp.ini
```

If you are running a webserver (Apache, Nginx, ...) or PHP-FPM, you have to restart it.

## Other operating systems

Compilation under other operating systems is not supported yet. Any help would be appreciated.
