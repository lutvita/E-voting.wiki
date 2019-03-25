Instalasi Nagios

      apt-get install nagios3 nagios-plugins

Sesudah itu akan diminta password, passwordnya samakan dengan password server

Menambahkan Client Windows

Copykan file localhost_nagios2.cfg dengan perintah

      cp /etc/nagios3/conf.d/localhost_nagios2.cfg /etc/nagios3/conf.d/windows_client.cfg

Sesudah itu konfigurasi file yang telah dicopykan tadi yaitu windows_client.cfg dengan perintah

nano /etc/nagios3/conf.d/windows_client.cfg lalu edit dibagian host_name, alias, address. fungsinya untuk mendaftakan Client dinagios server

        define host{
        use                     generic-host            ; Name of host template to use
        host_name               TedyMulyadi
        alias                   TedyMulyadi
        address                 200.200.10.5

Sesudah itu restart service Nagios

        /etc/init.d/nagios3 restart

Pengujiannya coba buka Browser diclient lalu ketikan di URL Ip Server/nagios3

Contoh 200.200.10.1/nagios3 sesudah itu isikan Username: nagiosadmin Password: password server

Sesudah itu maka akan diarahkan ke halaman Nagios, lalu klik bagian Host Groups maka disana akan kelihatan mana saja Client yang aktif, bisa dilihat pada Status UP