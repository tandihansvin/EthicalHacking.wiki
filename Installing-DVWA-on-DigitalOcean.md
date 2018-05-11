## Steps
### 1. Prepare and Create a Droplet
Fortunately, digitalocean already provide an ubuntu installation with apache inside it.
![droplet](https://github.com/tandihansvin/EthicalHacking/blob/master/8.%20Installing%20DVWA%20on%20DigitalOcean/1.jpg)
![setting](https://github.com/tandihansvin/EthicalHacking/blob/master/8.%20Installing%20DVWA%20on%20DigitalOcean/2.jpg)
### 2. Download DVWA on your server
Since it was a freshly installed ubuntu, we need to configure something. First, we need to install unzip by runnning `apt install unzip` command. Afterward,`cd /var/www` and download the DVWA into your machine<br>
`wget https://github.com/ethicalhack3r/DVWA/archive/master.zip`.<br>
`unzip master.zip`<br>
And we need to let any user to read and write the file by running this command:<br>
`chmod -R 755 DVWA-master`<br>
`chown -R www-data:www-data DVWA-master`
### 3. Configure the Apache
`cd /etc/apache2/sites-available`<br>