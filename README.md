# 在Windows上搭建本地Astrometry.net服务器
## 求解器编译
### Cygwin
``` shell
./setup-x86_64.exe -P gcc-core,gcc-g++,gcc-fortran,\
binutils,make,git,curl,wget,ccache,patch,libcairo-devel,\
libcfitsio-devel,libjpeg-devel,libnetpbm-devel,netpbm,\
libpng-devel,python39-devel,python39-numpy,python39-pip,\
python39-wheel,python39-cryptography,swig,file,pkg-config,\
zlib-devel,libbz2-devel,libwcs-devel,ninja,libopenblas,\
pkg-config,cmake,liblapack-devel,automake,nano
```
### Python
``` shell
pip install numpy==1.26.4 fitsio==1.3.0 scipy==1.11.4 \
-Csetup-args=-Dblas=blas -Csetup-args=-Dlapack=lapack && \
pip install matplotlib==3.5.3
```
### Astrometry.net源码编译
``` shell
cd /home/ && mkdir nova && cd nova
```
``` shell
git clone https://github.com/dstndstn/astrometry.net.git astrometry
cd astrometry
```
``` shell
make && make extra && make install
(echo "export PATH=\"\$PATH:/usr/local/astrometry/bin\"") >> ~/.bashrc
source ~/.bashrc
```
## Web服务器
### 环境配置
``` shell
pip install django social-auth-core social-auth-app-django uwsgi South simplejson
```
``` shell
cd /home/nova/astrometry/net/ && mkdir appsecrets && \
touch appsecrets/__init__.py && \
touch appsecrets/auth.py && touch appsecrets/django.py && 
cp appsecrets-example/django_db.py appsecrets
```
``` shell
cp settings_test.py settings.py
```
### 数据库配置
#### sqlite3
- Nothing
#### PostgreSQL
``` shell
./setup-x86_64.exe -q -P libpq-devel,libpq5
```
``` shell
pip install psycopg[c]
```
- 编辑`settings.py`
### 数据库初始化
``` shell
python manage.py makemigrations && \
python manage.py migrate && \
python manage.py makemigrations net && \
python manage.py migrate net && \
python manage.py loaddata fixtures/initial_data.json && \
python manage.py loaddata fixtures/flags.json
```
### 启动服务器
``` shell
cd /home/nova/astrometry/net/
python -u manage.py runserver 0.0.0.0:8080 & \
python -u process_submissions.py \
--solve-locally=/home/nova/astrometry/net/solvescript.sh & \
wait
```
## 部署服务器
- `gunicorn`部署WSGI服务，`nginx`作为前端代理并加载静态文件，`cygrunsrv`安装为Windows服务。
### 环境配置
``` shell
./setup-x86_64.exe -q -P nginx,cygrunsrv
```
``` shell
pip install gunicorn
```
``` shell
cd /home/nova/astrometry/net/
gunicorn wsgi -b 127.0.0.1:8080 -w 8
```
``` shell
cd /home/nova/astrometry/net/
python -u process_submissions.py --solve-locally=/home/nova/astrometry/net/solvescript.sh
```
### Nginx配置
- 编辑`/etc/nginx/nginx.conf`
```
    upstream app_server {
        server 127.0.0.1:8080 fail_timeout=0;
    }
```
```
    location /static/ {
        alias /home/nova/astrometry/net/static/;
    }
    location / {
        try_files $uri @proxy_to_app;
    }
    location @proxy_to_app {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://app_server;
    }
```
### 配置为Windows服务
- cygrunsrv...
