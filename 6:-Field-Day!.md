# Field Day
It is recommended that you bring two logging servers with you on Field Day, each with its own sdcard and the server fully installed. The Pi ZeroW, case, and 4G sdcard are all inexpensive. Having a duplicate system provides a level of insurance should problems arise. If the server dies for some reason (filesystem corruption, won't boot, etc.), the secondary server can be powered up in its place. Even if log entries have been made, each client logger should have a copy of the log data. When they connect to the backup server a sync (_push all_, _pull all_) can be performed to get all of the existing log entries onto the new server.

## In The Field
During your Field Day setup, power up the server and ensure that clients can connect to it successfully. When Field Day officially starts, log contacts using the HamLog clients.

Whenever you desire during Field Day, point a browser to the server to get quick stats on what's been logged. The main screen shows a summary of total contacts, provides buttons to export the logs, reboot, & shutdown the server, and displays a table showing the latest log entries recorded in the database.

[[images/FDLS_webmain.png|alt="main webpage"]]


# After Actions
After Field Day, while you're sitting around the campfire, point a browser to the server and revel at how well you all did. While you're there, use the _Export CSV_ button to pull a text copy of all the log entries, which can be opened using most spreadsheet software.

Once you've opened the export file in your favorite spreadsheet software, the necessary data can be extracted to fill out the official submission to ARRL.

Alternatively, from the main page, click the _Summary_ link near the top of the screen. This provides log data in a diferent format, which is conducive to filling out the summary sheet for submission to ARRL. NOTE: This summary display does *not* take into account GOTA stations, so if you had a GOTA station you'll need to use the CSV export instead.

[[images/FDLS_websubmit.png|alt="web interface log summary for arrl submission"]]


## Data Purge
The most surefire way to purge the log data (so you can start fresh next year) is to rebuild the server. If you do not wish to rebuild the server, the phpmyadmin interface can also be used to purge the log data.
