## Konfigurasi DNS

Masuk ke mode root

       sudo su

Install dns

      apt-get install bind9

Kemudian Edit File named.conf

      nano /etc/bind/named.conf

Lakukan Konfigurasi pada DNS

        zone "0.in-addr.arpa" {
        type master;
        file "/etc/bind/db.0";
        };

        zone "255.in-addr.arpa" {
        type master;
        file "/etc/bind/db.255";
        };

Simpan Konfigurasi

Masuk ke bind

        cd /etc/bind

Copykan file db.local ke db.poltek dan copykan juga file db.127 ke db.200

       cp db.lokal db.poltek

Edit db.poltek

       nano db.poltek

Lakukan konfigurasi pada db.poltek

       @       IN      SOA     200.200.10.1. root.localhost. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
       ;
       @       IN      NS      ns.bem.poltektedc.org.
       @       IN      A       200.200.10.1
       ns      IN      A       200.200.10.1
       www     IN      A       200.200.10.1
       http    IN      A       200.200.10.1

Copy db.127 ke db.10

       cp db.127 db.10

Lakukan konfigurasi pada db.10

       @       IN      SOA     bem.poltektedc.org. root.localhost. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
       ;

       @       IN      NS      ns.bem.poltektedc.org.
       10      IN      PTR     ns.bem.poltektedc.org.
       10      IN      PTR     www.bem.poltektedc.org.
       10      IN      PTR     http.bem.poltektedc.org.

Edit file named.conf

       nano named.conf.option

Lakukan perubahan pada named.conf
      
       zone "bem.poltektedc.org" {
       type master;

Restart DNS dan Check Status DNS

       service bind9 restart
       service bind9 status

Selesai  
       
