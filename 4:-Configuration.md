# Configuration
After installation, no further configuration should be necessary. However, if you desire, some settings can be customized:
* database username and password
* wifi SSID & passphrase
* IP addressing

## Database username and password
The perl-based server as well as some of the php scripts that support the web interface need to talk to the database. The server will query, insert, and update records. The web interface needs only to query. By default, the same database username and password is used by both the server and the web interface, as well as by the phpmyadmin interface.

It may be desirable to create a second database account for the web interface which has more limited access (i.e. can only SELECT). If such an account is created, the following files will need to be updated with the new credentials:
* /var/www/html/api/export.php
* /var/www/html/api/contacts.php
* /var/www/html/api/adif.php

If it is also desirable for the server to use a unique database account, the following file will need to be updated with the new credentials:
* /opt/FDLS/FDLS.pl

## WiFi SSID & Passphrase
The default installation can automatically configure a wireless adapter to act as an access point. When this is done, the default SSID and passphrase are both set to _fieldday_. As it is expected that Field Day operations will be isolated from each other by enough distance that there won't be the potential for wifi overlap (i.e. two Field Day groups both using the same SSID & passphrase within wifi range of each other).

If you desire that a different SSID and/or passphrase be used, either because of concerns about overlap or security (i.e. you don't want everyone to be able to find your passphrase because it is published in this repository), the following file can be edited to specify your new SSID and/or passphrase:
* /etc/hostapd/hostapd.conf

## IP Addressing
The default install, when configuring the system to act as an access point, uses addressing in the 172.16.54.0/24 network. If different addressing is desired, the following files must be updated:
* /etc/dhcpcd.conf
* /etc/udhcpd.conf

# ADIF Export
The default web interface provides a mechanism to export log entries from the database in CSV format. While hidden from view, another export function exists which attempts to export the database in ADIF format. This function is not currently made available in any obvious way through the current web interface. This is because the _mode_ data stored by HamLog clients does not comply with the ADIF specification (an issue is open regarding this; it must be addressed on the client software). The same problem exists within the CSV export, but as the CSV export function was already provided for by the original HLFDS server by Pignology it was decided to be left in. The CSV export, in its current form, can also be useful for generating the submission packet at the end of Field Day, even if it cannot be readily imported into another log repository.

If you desire to export the log data in ADIF format, even with invalid _mode_ values for some log entries, the export can be obtained by pointing directly to the export script on the server (note this link uses the default IP address of the server; if you have reconfigured your server to use a unique IP, change it here):

http://172.16.54.1/api/adif.php