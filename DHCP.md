## Konfigurasi DHCP

Masuk ke mode root

        sudo su

Update Ubuntu server dengan perintah

        apt-get update
        
Install dhcp

        apt-get install isc-dhcp-server

Pilih interfaces yang ingin menggunakan mode dhcp

        nano /etc/network/interfaces

Lalu masukan konfigurasi dhcp dan ip pada server

        auto enp0s3
        iface enp0s3 inet static
        address 200.200.10.1
        netmask 255.255.255.0
        network 200.200.10.0

        auto enp0s8
        iface enp0s8 inet dhcp

Simpan dengan ctrl + x lalu y, lalu di enter

Jika konfigurasi sudah tersimpan, restart dhcp menggunakan perintah

        service networking restart

Lalu check status dhcp nya

        service networking status

Jika dhcp telah aktif lakukan konfigurasi dengan perintah

        nano /etc/dhcp/dhcpd.conf

Lalu lakukan konfigurasi

        subnet 200.200.10.0 netmask 255.255.255.0 {
           range 200.200.10.10 200.200.10.254;
           option domain-name-servers 200.200.10.1;
           option domain-name "bem.poltektedc.org";
           option subnet-mask 255.255.255.0;
           option routers 200.200.10.1;
           }

Jika sudah simpan konfigurasi dan lakukan restart. Dan jangan lupa untuk mengecek status dhcp apakah masih aktif atau tidak.

