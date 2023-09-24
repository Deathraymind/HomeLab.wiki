This is a fairly simple install.
1. Install ubuntu server
2. In the install setup in Ubuntu server there is a option to install nextcloud check that and proceed with the setup.
3. User is nextcloud password is Qyfkr68984!
Now that its installed lets whitelist the domain so you can acsess it with nextcloud.deathraymind.net
1. sudo nano /var/snap/nextcloud/current/nextcloud/config/config.php
2. in the array section right below 0=>'ip_adrease', add the line 1 => 'nextcloud.deathraymind.net',
You are now done with the nextcloud install it is recommended to leave this VM as purely a nextcloud server. 
https://help.nextcloud.com/t/howto-add-a-new-trusted-domain/26