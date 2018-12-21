<br>一、配置环境：
<br>1）创建证书库工作目录：
<br>mkdir ca_work
<br>cd ca_work
<br>
<br>2）生成相关文件：
<br>mkdir srl certs newcerts
<br>touch index.txt serial
<br>echo 1000 > serial
<br>
<br>说明：index.txt为空，serial必须写入内容，且为字符串格式的数字（比如1000)
<br>
<br>
<br>3）查到openssl.cnf文件，并拷贝到ca_work目录下：
<br>find / -name openssl.cnf
<br>
<br>查询到的文件拷贝到ca_work目录下：
<br>例：
<br>ubuntu：
<br>cp /usr/lib/ssl/openssl.cnf ./
<br>
<br>centos：
<br>cp /etc/pki/tls/openssl.cnf ./
<br>
<br>注：根据实际查询的结果操作，如果查询不到，可能是未安装openssl，需要先安装openssl再操作。
<br>
<br>
<br>4）修改openssl.cnf文件的路径：
<br>vim openssl.cnf
<br>
<br>打开openssl.cnf，找到以下配置项：
<br>[ CA_default ]
<br>dir = 
<br>将该参数修改为ca_work的目录，使用绝对路径。
<br>
<br>
<br>5）回到上层目录：
<br>cd ..
<br>
<br>
<br>二、生成根证书：
<br>1）生成根证书私钥(key文件)
<br>openssl genrsa -aes256 -out ca.key 2048
<br>
<br>说明：输入私钥的密码，必须两次输入一样，记住该密码，后面会多次使用。
<br>
<br>2）生成根证书签发申请文件(csr文件)
<br>openssl req -new -key ca.key -out ca.csr -config ./ca_work/openssl.cnf
<br>
<br>说明：需要输入生成私钥的密码。
<br>
<br>这里必须输入以下几项：
<br>Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
<br>State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
<br>Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
<br>Common Name (eg, your name or your server's hostname) []:ceshi.com----- 域名
<br>
<br>说明：
<br>参见openssl.cnf文件中的配置：
<br>policy		= policy_match
<br>
<br># For the CA policy
<br>[ policy_match ]
<br>countryName		= match
<br>stateOrProvinceName	= match
<br>organizationName	= match
<br>
<br>commonName		= supplied
<br>
<br>match表示子证书需要与ca证书匹配，所以ca证书这里需要输入信息，并记得设置的内容，在生成子证书时，需要输入相同的内容。
<br>如果openssl.cnf文件中的这个配置所有不同，则需要根据实际配置操作。
<br>
<br>Common Name：该参数为域名（必填），在ca证书中可以输入ca，在子证书中可以输入其它内容。
<br>
<br>
<br>3）自签发根证书(crt文件)
<br>openssl x509 -req -days 3650 -sha1 -extensions v3_ca -signkey ca.key -in ca.csr -out ca.crt
<br>
<br>说明：需要输入生成私钥的密码。
<br>
<br>
<br>三、生成服务器私钥和证书：
<br>1）生成服务器证书私钥(key文件)
<br>openssl genrsa -aes256 -out server.key 2048
<br>
<br>说明：输入服务器私钥的密码，必须两次输入一样。
<br>
<br>
<br>2）备份私钥，并取消密码，方便后面使用时不再输入密码
<br>cp server.key server.key.old
<br>openssl rsa -in server.key.old -out server.key
<br>
<br>说明：提示输入服务器私钥的密码。
<br>
<br>
<br>3）生成服务器证书签发申请文件(csr文件)
<br>openssl req -new -key server.key -out server.csr -config ./ca_work/openssl.cnf
<br>
<br>说明：
<br>以下参数必须输入，并且与根证书的输入内容相同，参见根证书的说明：
<br>Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
<br>State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
<br>Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
<br>
<br>Common Name：该参数为域名，可以输入为该服务器的域名，如：server.com
<br>
<br>
<br>4）使用根证书和根私钥，签发服务器证书(crt文件)
<br>openssl ca -in server.csr -out server.crt -cert ca.crt -keyfile ca.key -config ./ca_work/openssl.cnf
<br>
<br>说明：这里提示输入密码时，需要输入根私钥的密码；提示选择时，输入y回车即可。
<br>
<br>
<br>5）生成pem文件，该文件包含了服务器私钥和证书，使用一个文件即可。
<br>cp server.key server.pem
<br>cat server.crt >> server.pem
<br>
<br>
<br>四、生成客户端私钥和证书：
<br>1）生成客户端证书私钥(key文件)
<br>openssl genrsa -aes256 -out client.key 2048
<br>
<br>说明：输入客户端私钥的密码，必须两次输入一样。
<br>
<br>
<br>2）备份私钥，并取消密码，方便后面使用时不再输入密码
<br>cp client.key client.key.old
<br>openssl rsa -in client.key.old -out client.key
<br>
<br>说明：提示输入客户端私钥的密码。
<br>
<br>
<br>3）生成客户端证书签发申请文件(csr文件)
<br>openssl req -new -key client.key -out client.csr -config ./ca_work/openssl.cnf
<br>
<br>说明：
<br>
<br>以下参数必须输入，并且与根证书的输入内容相同，参见根证书的说明：
<br>Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
<br>State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
<br>Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
<br>
<br>Common Name：该参数为域名，可以输入为该服务器的域名，如：server.com
<br>
<br>4）使用根证书和根私钥，签发客户端证书(crt文件)
<br>openssl ca -in client.csr -out client.crt -cert ca.crt -keyfile ca.key -config ./ca_work/openssl.cnf
<br>
<br>说明：这里提示输入密码时，需要输入根私钥的密码；提示选择时，输入y回车即可。
<br>
<br>
<br>5）生成pem文件，该文件包含了客户端私钥和证书，使用一个文件即可。
<br>cp client.key client.pem
<br>cat client.crt >> client.pem
<br>
<br>
<br>五、其它说明：
<br>
<br>自定义区域
<br>Country Name (2 letter code) [XX]:CN----------------------------------- 证书持有者所在国家
<br>State or Province Name (full name) []:BJ------------------------------- 证书持有者所在州或省份（可省略不填）
<br>Locality Name (eg, city) []:BJ----------------------------------------- 证书持有者所在城市（可省略不填）
<br>Organization Name (eg, company) []:NH---------------------------------- 证书持有者所属组织或公司
<br>Organizational Unit Name (eg, section) []:.---------------------------- 证书持有者所属部门（可省略不填）
<br>Common Name (eg, your name or your server's hostname) []:ceshi.com----- 域名
<br>Email Address []:------------------------------------------------------ 邮箱（可省略不填）
<br>challenge password:.....................................................自定义密码
<br>An optional company name：..............................................可选公司名称
<br>