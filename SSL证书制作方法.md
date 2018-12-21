一、配置环境：<br>
1）创建证书库工作目录：<br>
mkdir ca_work <br>
cd ca_work

2）生成相关文件：
mkdir srl certs newcerts
touch index.txt serial
echo 1000 > serial

说明：index.txt为空，serial必须写入内容，且为字符串格式的数字（比如1000)


3）查到openssl.cnf文件，并拷贝到ca_work目录下：
find / -name openssl.cnf

查询到的文件拷贝到ca_work目录下：
例：
ubuntu：
cp /usr/lib/ssl/openssl.cnf ./

centos：
cp /etc/pki/tls/openssl.cnf ./

注：根据实际查询的结果操作，如果查询不到，可能是未安装openssl，需要先安装openssl再操作。


4）修改openssl.cnf文件的路径：
vim openssl.cnf

打开openssl.cnf，找到以下配置项：
[ CA_default ]
dir = 
将该参数修改为ca_work的目录，使用绝对路径。


5）回到上层目录：
cd ..


二、生成根证书：
1）生成根证书私钥(key文件)
openssl genrsa -aes256 -out ca.key 2048

说明：输入私钥的密码，必须两次输入一样，记住该密码，后面会多次使用。

2）生成根证书签发申请文件(csr文件)
openssl req -new -key ca.key -out ca.csr -config ./ca_work/openssl.cnf

说明：需要输入生成私钥的密码。

这里必须输入以下几项：
Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
Common Name (eg, your name or your server's hostname) []:ceshi.com----- 域名

说明：
参见openssl.cnf文件中的配置：
policy		= policy_match

# For the CA policy
[ policy_match ]
countryName		= match
stateOrProvinceName	= match
organizationName	= match

commonName		= supplied

match表示子证书需要与ca证书匹配，所以ca证书这里需要输入信息，并记得设置的内容，在生成子证书时，需要输入相同的内容。
如果openssl.cnf文件中的这个配置所有不同，则需要根据实际配置操作。

Common Name：该参数为域名（必填），在ca证书中可以输入ca，在子证书中可以输入其它内容。


3）自签发根证书(crt文件)
openssl x509 -req -days 3650 -sha1 -extensions v3_ca -signkey ca.key -in ca.csr -out ca.crt

说明：需要输入生成私钥的密码。


三、生成服务器私钥和证书：
1）生成服务器证书私钥(key文件)
openssl genrsa -aes256 -out server.key 2048

说明：输入服务器私钥的密码，必须两次输入一样。


2）备份私钥，并取消密码，方便后面使用时不再输入密码
cp server.key server.key.old
openssl rsa -in server.key.old -out server.key

说明：提示输入服务器私钥的密码。


3）生成服务器证书签发申请文件(csr文件)
openssl req -new -key server.key -out server.csr -config ./ca_work/openssl.cnf

说明：
以下参数必须输入，并且与根证书的输入内容相同，参见根证书的说明：
Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司

Common Name：该参数为域名，可以输入为该服务器的域名，如：server.com


4）使用根证书和根私钥，签发服务器证书(crt文件)
openssl ca -in server.csr -out server.crt -cert ca.crt -keyfile ca.key -config ./ca_work/openssl.cnf

说明：这里提示输入密码时，需要输入根私钥的密码；提示选择时，输入y回车即可。


5）生成pem文件，该文件包含了服务器私钥和证书，使用一个文件即可。
cp server.key server.pem
cat server.crt >> server.pem


四、生成客户端私钥和证书：
1）生成客户端证书私钥(key文件)
openssl genrsa -aes256 -out client.key 2048

说明：输入客户端私钥的密码，必须两次输入一样。


2）备份私钥，并取消密码，方便后面使用时不再输入密码
cp client.key client.key.old
openssl rsa -in client.key.old -out client.key

说明：提示输入客户端私钥的密码。


3）生成客户端证书签发申请文件(csr文件)
openssl req -new -key client.key -out client.csr -config ./ca_work/openssl.cnf

说明：

以下参数必须输入，并且与根证书的输入内容相同，参见根证书的说明：
Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司

Common Name：该参数为域名，可以输入为该服务器的域名，如：server.com

4）使用根证书和根私钥，签发客户端证书(crt文件)
openssl ca -in client.csr -out client.crt -cert ca.crt -keyfile ca.key -config ./ca_work/openssl.cnf

说明：这里提示输入密码时，需要输入根私钥的密码；提示选择时，输入y回车即可。


5）生成pem文件，该文件包含了客户端私钥和证书，使用一个文件即可。
cp client.key client.pem
cat client.crt >> client.pem


五、其它说明：

自定义区域
Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
Locality Name (eg, city) []:BJ----------------------------------------- 证书持有者所在城市（可省略不填）
Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
Organizational Unit Name (eg, section) []:.---------------------------- 证书持有者所属部门（可省略不填）
Common Name (eg, your name or your server's hostname) []:ceshi.com----- 域名
Email Address []:------------------------------------------------------ 邮箱（可省略不填）
challenge password:.....................................................自定义密码
An optional company name：..............................................可选公司名称
