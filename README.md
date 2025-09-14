
# Kali + Metasploit

1. Run Metasploit
```
docker exec -it metasploitable2 bash
```

2. Start service ตัวหลักที่ต้องการสแกน (ตัวอย่างบาง service)
```
# SSH
service ssh start

# FTP
/etc/init.d/vsftpd start  # บาง image ใช้ path นี้

# Telnet
/etc/init.d/openbsd-inetd start

# HTTP
service apache2 start

# MySQL
service mysql start
```

3. ตรวจสอบ port เปิด:
```
netstat -tulnp
```
