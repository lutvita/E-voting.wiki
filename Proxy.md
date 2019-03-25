Masuk mode root

     sudo su

Install Proxy Server

     apt-get install squid3

Masuk file squid

     nano /etc/squid/squid.conf

Lakukan Konfigurasi

     acl CONNECT method CONNECT
     acl bloksitus dstdomain .detik.com. www.detik.com
     http_access deny bloksitus
     http_access allow all

Membuat file “urlblok.txt” pada direktori squid

     nano /etc/squid/urlblok.txt

Blok situs yang diinginkan

     youtube.com          www.youtube.com

Selesai