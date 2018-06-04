### 推荐一个好文. 

[请给你的 Laravel 一份更好的 Nginx 配置](https://yii.im/posts/the-right-way-to-set-nginx-for-laravel/)

### 我自己的配置. 使用的 `docker`. 

```shell
server {
    server_name  laravel.com;
    listen       80;
    root         /app/laravel.com/public;
    index        index.html index.htm index.php;

    location / {
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;

        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ .*\.php(\/.*)*$ {
        fastcgi_pass   php7:9000;
        include        fastcgi_params;
    }
}
```