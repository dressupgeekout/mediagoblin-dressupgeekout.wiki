Welcome to the mediagoblin-dressupgeekout wiki!

# Deployment on NetBSD/evbarm (rough draft)

```
export PKG_PATH=http://cdn.netbsd.org/pub/pkgsrc/packages/NetBSD/earmv7hf/9.0_2020Q2/All
pkg_add pkgin
pkgin update
pkgin install git nodejs py37-{Pillow,virtualenv,lxml,sqlite3} coreutils gmake automake ca-certificates

# so i had to install npm by hand, heh
tar -xJv -f pkgsrc.tar.xz -C /usr
cd /usr/pkgsrc/lang/npm
make bin-install

# OK back to business
git clone url/for/mediagoblin
git checkout dressupgeekout
git submodule update --init
./bootstrap.sh
./configure (with the appropriate env var)
gmake CP=gcp

# make the user_dev dir
./bin/gmg dbupdate
./bin/gmg new user (charlotte)
./bin/gmg makeadmin charlotte
```