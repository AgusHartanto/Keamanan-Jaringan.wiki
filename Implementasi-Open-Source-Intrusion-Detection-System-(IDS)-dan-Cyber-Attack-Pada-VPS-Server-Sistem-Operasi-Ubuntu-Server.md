**Implementasi _Open Source Intrusion Detection System_ (IDS) dan _Cyber Attack_ Pada _VPS Server_ Sistem Operasi _Ubuntu Server_**

Suricata merupakan software yang bisa digunakan untuk melakukan kegiatan _Network IDS, IPS_ dan _Network Security Monitoring engine_. Suricata merupakan _software Open Source_ yang dikembangkan oleh organisasi _non-profit_ dari _Open Information Security Foundation_ (OISF).

1. Siapkan berbagai aplikasi pendukung sebelum menginstalasi suricata.

    `sudo apt-get update`

    `sudo apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev \`
    
    `build-essential autoconf automake libtool libpcap-dev libnet1-dev \`
    
    `libyaml-0-2 libyaml-dev zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 \`
   
    `make libmagic-dev`

2. Install Suricata
   
   `apt-get install suricata –y`

3. Ketika proses selesai, untuk dapat melihat versi suricata masukan perintah berikut:
   
   `sudo suricata --build-info`

4. Untuk mengecek suricata sudah terinstal/sudah aktif masukan perintah berikut:

   `sudo systemctl status suricata`

5. Sekarang kita perlu membuat file dokumen teks kosong untuk bernama _local.rules _di dalam folder aturan suricata

   `touch /etc/suricata/rules/local.rules`

6. Setelah itu buka file konfigurasi menggunakan nano untuk membuat beberapa perubahan di dalamnya.

   `nano /etc/suricata/suricata.yaml`

7. Di sini kami telah menetapkan _HOME_NET 139.180.219.0_.
   ![](https://user-images.githubusercontent.com/32896392/73118925-6a06f180-3f8d-11ea-9866-9a2105a26c52.png)
   Jika sudah tekah CTRL+X , Y dan ENTER . untuk menyimpan konfigurasi


8. Sekarang buka file local.rules untuk menambahkan aturan penyaringan jaringan.

   `nano /etc/suricata/rules/local.rules`

9. Kemudian masukan _script_  dibawah ini kemudian simpan

   `alert icmp any any -> 192.168.1.111 any (msg: “ICMP detected”; sid:10000001;)`

![image](https://user-images.githubusercontent.com/32896392/73118987-32e51000-3f8e-11ea-9089-27997ee4e7e6.png)

10. Sekarang jalankan perintah berikut untuk membuat GRO _(Generic receive offload)_ dinonaktifkan pada _interface_ 
    tertentu dengan bantuan Ethtool.

    `ethtool -K ens3 gro off`

11. Masukan preintah dibawah ini untuk menghidupkan NIDS mode di suricata

    `suricata -c /etc/suricata/suricata.yaml -i ens3`
![image](https://user-images.githubusercontent.com/32896392/73119020-bb63b080-3f8e-11ea-8e99-93ae2d7414ee.png)

12. Sekarang coba lakukan pemindaian Nmap terhadap server Suricata menggunakan OS Kali Linux dengan perintah berikut:

     `nmap -sS -v -n -A 139.180.219.239 -T4`
![image](https://user-images.githubusercontent.com/32896392/73119063-5492c700-3f8f-11ea-91cb-c1e2dcd8231d.png)

13. Setelah proses nmap selesai di server Suricata, periksa log dengan perintah berikut:
   
    `tail -f /var/log/suricata/fast.log`
![image](https://user-images.githubusercontent.com/32896392/73119088-9facda00-3f8f-11ea-8ca4-382a7d606f34.png)

**Referensi**

https://suricata.readthedocs.io/en/suricata-5.0.1/quickstart.html

https://medium.com/@Alibaba_Cloud/how-to-install-suricata-ids-on-ubuntu-16-04-b6dcca70472c

https://www.hackingarticles.in/configure-suricata-ids-ubuntu/

https://lms.onnocenter.or.id/wiki/index.php/Instalasi_Suricata





