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
> Sets the address and port for IP on which the server will accept requests. Both address and port, or only address or only port can be specified. If only address is given, the port 80 is used. If the directive is not present then either *:80 is used if nginx runs with the superuser privileges, or *:8000 otherwise.

> The default_server parameter, if present, will cause the server to become the default server for the specified address:port pair. If none of the directives have the default_server parameter then the first server with the address:port pair will be the default server for this pair.
- - -  
### server_name
**Syntax:**  `server_name name ...;`

**Default:**  `server_name "";`

**Context:**  server

> Sets names of a virtual server
- - -  

### error_page
**Syntax:**  `error_page code ... [=[response]] uri;`

**Default:** 

**Context:**  server location, if in location

- - -

### client_max_body_size
**Syntax:** `client_max_body_size size;`

**Default:** `client_max_body_size 1m;`

**Context:** server location

> Sets the maximum allowed size of the client request body. If the size in a request exceeds the configured value, the 413 (Request Entity Too Large) error is returned to the client. Please be aware that browsers cannot correctly display this error. Setting size to 0 disables checking of client request body size.

- - -

### return
**Syntax:** `return code [text];`
`return code URL;`
`return URL;`

**Default:**

**Context:** server location if

> Stops processing and returns the specified code to a client. The non-standard code 444 closes a connection without sending a response header. Starting from version 0.8.42, it is possible to specify either a redirect URL (for codes 301, 302, 303, 307, and 308) or the response body text (for other codes). A response body text and redirect URL can contain variables. As a special case, a redirect URL can be specified as a URI local to this server, in which case the full redirect URL is formed according to the request scheme ($scheme) and the [server_name_in_redirect](https://nginx.org/en/docs/http/ngx_http_core_module.html#server_name_in_redirect) and [port_in_redirect](https://nginx.org/en/docs/http/ngx_http_core_module.html#port_in_redirect) directives.
> In addition, a URL for temporary redirect with the code 302 can be specified as the sole parameter. Such a parameter should start with the “http://”, “https://”, or “$scheme” string. A URL can contain variables.

- - -

### root
**Syntax:** `root path;`

**Default:** `root html;`

**Context** server, location, if in location

> Sets the root directory for requests.

> The path value can contain variables, except $document_root and $realpath_root. A path to the file is constructed by merely adding a URI to the value of the root directive. If a URI has to be modified, the [alias](https://nginx.org/en/docs/http/ngx_http_core_module.html#alias) directive should be used.

- - -

### autoindex
**Syntax:** `autoindex on \| off;`

**Default:** `autoindex off;`

**Context** server, location

> Enables or disables the directory listing output.

- - -

### allow
**Syntax:** `allow address | all;`

**Default:**

**Context:** limit_expect

> Allows access for the specified network or address

- - -

### deny
**Syntax:** `deny address | all;`

**Default:**

**Context:** limit_expect

> Denies access for the specified network or address

- - -

## ブロックディレクティブの詳細

### server



> Sets configuration for a virtual server. There is no clear separation between IP-based (based on the IP address) and name-based (based on the “Host” request header field) virtual servers. Instead, the [listen](https://nginx.org/en/docs/http/ngx_http_core_module.html#listen) directives describe all addresses and ports that should accept connections for the server, and the [server_name](https://nginx.org/en/docs/http/ngx_http_core_module.html#server_name) directive lists all server names. Example configurations are provided in the “[How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html)” document.

- - -

### location

> Sets configuration depending on a request URI.

- - -

### limit_except
**Syntax:** `limit_except method ... { ... }`

**Context:** location

> The method parameter can be one of the following: GET, POST, DELETE.

- - -

## 参考文献
### nginxのディレクティブの基本的なルール

https://nginx.org/en/docs/beginners_guide.html#conf_structure

### nginxの各ディレクティブの詳細

https://nginx.org/en/docs/http/ngx_http_core_module.html