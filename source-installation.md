# Choose your OS
- [Ubuntu16.04/18.04](#Ubuntu16.04/18.04)
- [CentOS 7](#CentOS 7)
- [MacOSX](#MacOSX)
- [Windows 10](#Windows 10)

# Ubuntu16.04/18.04
# CentOS 7

# MacOSX

## Required libraries
```
brew install cmake pkg-config openssl boost mysql libsodium
```

### cmake (version >= 3.5.1)
 - Test cmake version :
  ```
  cmake --version
  ```

### openssl (version >= 1.0)
 - Test openssl version : 
  ```
  `brew --prefix openssl`/bin/openssl version
  ```
 - If "no OPENSSL_ROOT_DIR" error occured, set enviroment variable : 
  ```
  echo "export OPENSSL_ROOT_DIR=`brew --prefix libsodium`" >> ~/.bash_profile && . ~/.bash_profile
  ```

### boost (version >= 1.58.0)
 - Test boost version : 
  ```
  grep "#define BOOST_VERSION " ${BOOST_ROOT}/include/boost/version.hpp
  ```
 - If "no BOOST_ROOT" error occured, set enviroment variable : 
  ```
  echo "export BOOST_ROOT=`brew --prefix boost`" >> ~/.bash_profile && . ~/.bash_profile
  ```


### MySQL (version >= 5.7.20)
 - Test mysql version : 
  ```
  mysql --version
  ```

### sodium (version >= 1.0.8)
 - Test sodium version : 
  ```
  pkg-config --exists libsodium && pkg-config --version libsodium
  ```
 - If "no sodium" error occured, set enviroment variable : 
  ```
  echo "export PKG_CONFIG_PATH=`brew --prefix libsodium`/lib/pkgconfig:\${PKG_CONFIG_PATH}" >> ~/.bash_profile && . ~/.bash_profile
  ```


## Installation

### clone source to local
```shell
git clone https://github.com/FissionAndFusion/FnFnMvWallet-Pre.git
```
### create build folder
```shell
cd FnFnMvWallet-Pre

mkdir build

cd build
```
### build
```shell
cmake ..

make

# test
./src/multiverse --help=true
```

# Windows 10