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

