### VPC Setup
- In the VPC Console, we're going to "Create VPC"
- Follow this image

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/bbcf20c3-65fc-44e9-b0c6-50b363afa23b)

### Subnet Setup
- In the sidebar, press subnets

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/98fc98d3-0fdf-44ce-a32d-04e295404688)

- Click Create Subnet

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/8fc78190-22c2-4135-82e9-dd7a436b5590)

- Follow these entries and click create subnet

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/76f6bb27-bbf7-43a0-a1a4-0892cdb6c41b)

- Create a new subnet, follow this screenshot, then create the subnet

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/a0140ece-9a54-49d2-b448-1b5f90eab294)

### IGW Setup
- Navigate to "Internet Gateways" in the sidebar

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/f66a0a92-7204-4c72-8f3e-32383719b062)

- Click Create IGW

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/dcc3499b-9e03-4207-a925-0fbaa3d4478a)

- Enter the IGW Name

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/e5718b82-5c06-4bdb-8804-53618e41ff7f)

### Attach IGW to VPC
- Press the actions button, and attach to VPC

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/b035a053-64e4-4550-96db-4c212370e4bf)

### Elastic IPs
- Go to the Elastic IP sidebar

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/e2e82f7f-a013-4e8c-a4b7-94b1aeea4e65)

- Allocate the IP to jumpbox

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/a6d4e5e5-eb6f-47af-8246-6afdb450f979)

- Repeat that with the webserver

### Routing Tables
- Go to the routing tables sidebar

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/c4510322-f89b-42e2-a527-b0def6140854)

- Create the routing table:

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/c18739be-9d62-4990-b57e-8574f21328da)

### Associate Subnets
- Go back to routing tables, select the Public-RT, Edit subnet associations

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/49b43e4d-e83d-4eac-a951-62f6cfb3cfb1)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/f48882be-1ee6-48a6-a833-2bd5a837997a)

- Then do it with Private Subnet

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/87768429-191c-4d97-a21a-2bbea64af779)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/5784af7e-82c5-40be-b025-af372e8b5c9d)

### Allow traffic into the VPC
- Click on public-route-table, actions, edit routes, and follow the steps

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/a00bb54d-28cc-43ec-8c4a-8b7d9e5b7899)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/88e361c8-50a7-4a12-95aa-9e84f5326fef)

## Create EC2 Instances
### - Jumpbox

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/7317b619-884e-4280-b6cd-8e6ec0e8b78f)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/17fe50fe-4372-4990-ad27-e66536df39a1)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/8efabaa3-d146-437f-8cb0-12ccc6c3e390)

### Webserver

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/4060e7ce-ee68-4f36-81a8-7a94c802c78b)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/769236d9-2401-4b0d-ad6a-d77d16bf6ee1)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/9293946d-d044-4727-9d9f-503cb97d9a35)

### MySQL

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/72d95d09-f0de-486b-9ff7-939e5d4e60cc)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/df5fd630-0830-499f-a0bd-799754076476)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/adca8365-f7fd-4551-bbdd-cb98a0e424eb)


### WebServer Security Group

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/c398524b-191d-4a7c-ad7e-d01a2576b1a3)

### MySQL Security Group

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/60856876-2119-46bf-80d4-59b253c3a8df)

### Nat Gateway

- Go back to the VPC console

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/270a3a67-f641-4b65-9b11-3ecee67f17ae)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/fb205d49-f42a-4b3c-b7aa-d534e931988b)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/e8451e41-e241-4913-941a-296ce9f312e6)

### Update the Private RT

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/bccaaa79-b225-48a2-ad1f-db09d83634ea)


![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/9a3fc70a-7b95-429f-928f-aaa07c849638)

### Lamp Stack

- Head back to EC2 console, and associate Elastic IPs with WS and JB

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/401c7dc2-fa6a-4864-850e-f1a9e8c19fbc)

- It would be in that menu if I hadn't already done it

### SSH

- SCP the key into the jumpbox (before that, set its permissions so it can actually be scp'd)

```icacls "C:\Users\markh\Downloads\markdrivepairpem.pem" /reset```

```icacls "C:\Users\markh\Downloads\markdrivepairpem.pem" /grant:r "username:(R)"```

```icacls "C:\Users\markh\Downloads\markdrivepairpem.pem" /inheritance:r```

```scp -i .\markdrivepairpem.pem .\markdrivepairpem.pem ubuntu@18.211.111.20:/home/ubuntu```


- SSH into the jumpbox with the Elastic IP

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/8b98990b-41e5-42d5-a189-275deefbbed1)

- Change the .pem files permissions in the jumpbox 

```chmod 400 markdrivepairpem.pem```

- SSH into the mysql/webserver:

```ssh -i markdrivepairpem.pem ubuntu@10.10.10.25 or 10.10.15.60``

### Install MySQL

```sudo apt install mysql-server```

```sudo mysql```

```ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';```

```exit```

```sudo mysql_secure_installation``` (Making sure to answer no to the first option, and yes to the rest)

```mysql -u root -p```

### MySQL setup

```CREATE DATABASE wordpress_db;```

```CREATE USER 'wp_user'@'10.10.10.25' IDENTIFIED BY 'password';```

```GRANT ALL ON wordpress_db.* TO 'wp_user'@'10.10.10.25';```

```FLUSH PRIVILEGES;```

```exit```

- Now we need to give MySQL an address to listen for connections from:

- Navigate to the MySQL cnf file:

```nano /etc/mysql/mysql.conf.d/mysqld.cnf```

- Find the bind-address line, and change it to the webserver's IP

- Save and reboot MySQL

### Apache Install

```sudo apt install apache2``` (If this doesn't work, run ```sudo apt update```)

```sudo enable apache2```

- Browse to the WebServer to verify apache is working, making sure you're navigating to it in HTTP mode.

### PHP

- Install the PHP packages

```sudo apt install php libapache2-mod-php php-mysql```

```php -v```

### Wordpress Install

- Make sure you're on the webserver, run these commands:

```cd /tmp && wget https://wordpress.org/latest.tar.gz``` (Downloads the wordpress zip)

```tar -xvf latest.tar.gz``` (Extracts the wordpress libraries)

```sudo cp -R wordpress /var/www/html/``` (This copies the wordpress directories into the apache HTML directory)

```sudo chown -R www-data:www-data /var/www/html/wordpress/```

```sudo mkdir /var/www/html/wordpress/wp-content/uploads```

### Wordpress configuration

- Browse to the webserver's wordpress IP: http://http://50.19.126.207/wordpress/

- It should have a language selection box, select English and press continue

- Fill it out using the information above when we were setting the MySQL db:

- DB Name: ```wordpress_db```

- Password: ```password```

- Host: ```10.10.15.60```

- Finish the setup

- Login

- Login with everything that we've set









