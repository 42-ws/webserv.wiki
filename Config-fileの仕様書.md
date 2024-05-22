## ディレクティブの基本
### シンプルディレクティブ
#### 定義
ブロックディレクティブの中でwebservの設定を決めるディレクティブ
#### 文法　_name value;_
- nameとvalueの間は空白文字
- ;で終わる
#### 例
```
listen :80;
```

### ブロックディレクティブ
#### 定義

### 文法
- 入れ子状態
- 階層構造
	- server: 複数可
	- location: 複数可
        - limit_expect: 複数可
```
server {
   location / {
     
   }
   
   location /save {
   }
}

server {
}
```

## ディレクティブの詳細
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
nginxのディレクティブの基本的なルール
https://nginx.org/en/docs/beginners_guide.html#conf_structure

nginxの各ディレクティブの詳細
https://nginx.org/en/docs/http/ngx_http_core_module.html