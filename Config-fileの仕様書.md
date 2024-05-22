## ディレクティブの基本

### シンプルディレクティブ
#### 定義 webservの設定を決める構成要素。
#### 文法　_name value;_
- nameとvalueの間は空白文字
- ;で終わる
#### 例
```
listen :80;
```

- - -

### ブロックディレクティブ
#### 定義　特定の役割を持ったシンプルディレクティブの構造体
#### 文法　_context {simple directive | block directive(条件あり) }_
- '{' で始まり、'}'で終わる
- context　は以下の3つの内どれかを指す。
  - server: 複数定義可
  - location: 複数定義可
  - limit_expect: 複数定義可
- [シンプルディレクティブ](https://github.com/s1-haya/webserv/wiki/Config-file%E3%81%AE%E4%BB%95%E6%A7%98%E6%9B%B8/_edit#%E3%82%B7%E3%83%B3%E3%83%97%E3%83%AB%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%81%AE%E8%A9%B3%E7%B4%B0)はcontextによって{}を囲むことができるかどうか変わる
- serverはlocationを囲むことができ、locationはlimit_expectを囲むことができる。
#### 例
```
server {
   location / {
       limit_expect {
       }
   }
   
   location /save {
   }
}

server {
}
```

- - -

## シンプルディレクティブの詳細
### listen
**Syntax:**  `listen address[:port] [default_server]`

**Default:**  `listen *:80 \| *:8000;`

**Context:**  server
- - -  
### server_name
**Syntax:**  `server_name name ...;`

**Default:**  `server_name "";`

**Context:**  server
- - -  


### 参考文献
#### nginxのディレクティブの基本的なルール

https://nginx.org/en/docs/beginners_guide.html#conf_structure

#### nginxの各ディレクティブの詳細

https://nginx.org/en/docs/http/ngx_http_core_module.html