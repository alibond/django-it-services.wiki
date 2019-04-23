## Aggiornare SQlite 
* Django 2.2 necessita di una versione > 3.8
* Sito ufficiale: https://www.sqlite.org/download.html
````
    cd /opt
    wget https://www.sqlite.org/2019/sqlite-autoconf-3270200.tar.gz
    tar xvfz sqlite-autoconf-3270200.tar.gz
    cd sqlite-autoconf-3270200
    ./configure
    make
    make install
````
* Aggiungere il percorso di ricerca per le librerie (info su: https://www.gabrielemerli.com/?p=70)
````
 cd /etc/ld.so.conf.d/
 echo /usr/local/lib >> sqlite3.27.2.conf
 ldconfig -v
````

## Python e il resto
* Installare Python3.6
````
 yum install centos-release-scl
 yum install python36
 yum install python36-devel
````

* Creare ambiente virtualenv e installare i pacchetti Python
````
 cd /opt/
 yum install centos-release-scl
 yum install python36
 python3.6 -m venv djangovenv2.2
 
 source djangovenv2.2/bin/activate
 pip install --upgrade pip
 pip install django
 
 pip install django-bootstrap4
 pip install django-crispy-forms
 pip install django-ldapdb

````
* Installare la versione di mod_wsgi compilata per python36, vedi https://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html
````
 tar xvfz mod_wsgi4.5.6.tar.gz
 cd mod_wsgi-4.6.5/
 ./configure --with-python=/usr/bin/python36
 make
 make install
````



