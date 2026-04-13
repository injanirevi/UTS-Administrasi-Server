#UTS Administrasi Server
1. Provisioning EC2: -Membuat instance EC2 -Memilih OS Ubuntu 22.04 -Menggunakan tipe t2.micro -Menambahkan Elastic IP
![alt text](image-one.png)

2. Konfigurasi Security Group: -Port 80 → 0.0.0.0/0 -Port 22 → My IP
![alt text](image-two.png)

3. Instalasi Nginx: -Perintah yang digunakan (sudo apt update sudo apt install nginx -y sudo systemctl start nginx sudo systemctl enable nginx) -Cek status (sudo systemctl status nginx)
![alt text](image-three.png)

4. Monitoring CloudWatch: -Membuat alarm CPU > 80% -Status: OK
![alt text](image-four.png)

5. Monitoring Elastic IP
![alt text](image-five.png)

6. Deployment Web CV: -Upload file menggunakan FileZilla -Pindahkan ke (/var/www/html) -Atur permission (sudo chown -R www-data:www-data /var/www/html sudo chmod -R 755 /var/www/html) -Akses via browser menggunakan Elastic IP
![alt text](image-six.png)

