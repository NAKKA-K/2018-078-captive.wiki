# Django + Nginx

## Djangoのアプリケーションを作成する
(省略)

## Djangoのstaticディレクトリを作成
staticディレクトリの場所を設定  
`mySite/settings.py`  
```
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
```
設定した場所にstaticディレクトリを作成し、静的ファイルを配置する  
```
$ python manage.py collectstatic
```

---

## Nginxのインストール
```
$ sudo apt install nginx
```

## Nginxの起動
```
$ nginx
```

## Nginxの停止
```
$ nginx -s stop
```

---

## uWSGIの導入
```
$ pip install uwsgi
```

## uWSGIサーバーの起動
Djangoのrunserverを肩代わりすることができるため、
これ単体でもサーバーとして運用できる  

```
$ uwsgi --http :8000 --module mySite.wsgi
```

## Nginx用のパラメータファイル設定
`uwsgi_params`  
```
uwsgi_param  QUERY_STRING       $query_string;
uwsgi_param  REQUEST_METHOD     $request_method;
uwsgi_param  CONTENT_TYPE       $content_type;
uwsgi_param  CONTENT_LENGTH     $content_length;
 
uwsgi_param  REQUEST_URI        $request_uri;
uwsgi_param  PATH_INFO          $document_uri;
uwsgi_param  DOCUMENT_ROOT      $document_root;
uwsgi_param  SERVER_PROTOCOL    $server_protocol;
uwsgi_param  REQUEST_SCHEME     $scheme;
uwsgi_param  HTTPS              $https if_not_empty;
 
uwsgi_param  REMOTE_ADDR        $remote_addr;
uwsgi_param  REMOTE_PORT        $remote_port;
uwsgi_param  SERVER_PORT        $server_port;
uwsgi_param  SERVER_NAME        $server_name;
```

## Nginxの設定
プロジェクト直下に設定ファイルを配置  
uWSGIとnginxのポート番号は違うものでないと、衝突してエラーになります  
`mySite_nginx.conf`  
```
upstream django {
    server 127.0.0.1:8001;
}

# configuration of the server
server {
    listen 8000;
    server_name 127.0.0.1;
    charset utf-8;

    location /static {
        alias [PATH]/mySite/static;
    }

    location / {
        alias [PATH]/mySite/uwsgi_params;
    }
}
```

## Nginxの設定ファイルをサーバー側に対応させる
```
$ sudo ln -s [PATH]/mySite/mySite_nginx.conf [PATH]/etc/nginx/sites-enabled/
```

---

## 本番稼働
上のuwsgi起動とオプションが違うのは、  
uwsgiだけでサーバーを動かす場合と、  
nginxとdjangoの受け渡しにしか使わない場合によって変わっている  
```
$ uwsgi --socket :8001 --module mySite.wsgi
```

