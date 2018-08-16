# macosx

## main process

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

## require libraries

### cmake (version >= 3.5.1)
 - Test cmake version :
  ```
  cmake --version
  ```
 - Install cmake :
  ```
  brew install cmake
  ```

### pkg-config
 - Test pkg-config : 
  ```
  pkg-config --version
  ```
 - Install pkg-config :
  ```
  brew install pkg-config
  ```

### openssl (version >= 1.0)
 - Test openssl version : 
  ```
  `brew --prefix openssl`/bin/openssl version
  ```
 - Install openssl : 
  ```
  brew install openssl
  ```
 - Set enviroment variable : 
  ```
  echo "export OPENSSL_ROOT_DIR=`brew --prefix libsodium`" >> ~/.bash_profile && . ~/.bash_profile
  ```

### boost (version >= 1.58.0)
 - Test boost version : 
  ```
  grep "#define BOOST_VERSION " ${BOOST_ROOT}/include/boost/version.hpp
  ```
 - Install boost : 
  ```
  brew install boost
  echo "export BOOST_ROOT=`brew --prefix boost`" >> ~/.bash_profile && . ~/.bash_profile
  ```


### MySQL (version >= 5.7.20)
 - Test mysql version : 
  ```
  mysql --version
  ```
 - Install mysql : 
  ```
  brew install mysql
  ```

### sodium (version >= 1.0.8)
 - Test sodium version : 
  ```
  pkg-config --exists libsodium && pkg-config --version libsodium
  ```
 - Install libsodium : 
  ```
  brew install libsodium
  ```
 - Set enviroment variable : 
  ```
  echo "export PKG_CONFIG_PATH=`brew --prefix libsodium`/lib/pkgconfig:\${PKG_CONFIG_PATH}" >> ~/.bash_profile && . ~/.bash_profile
  ```


 