When the server receives log data from the client it has to decide what to do with it. In theory, one of three things should happen:

1. A log entry is sent
2. A request is sent asking the server to return all the log data to the client
3. A client disconnects

The first and last case are easy to identify. In theory, the only other data coming in should be a log entry. However, without performing error checking on the log entries there is a possibility for mangled log entry could corrupt data in the database, or cause the server to incorrectly parse the next pieces of log data.

Some of the incoming data is hidden from the user. While the server checks that data, the details of those checks will not be documented here. The error checks concerned with user-entered data are:

* Device Name: Must be a capital letter A followed by a - and then followed by one to three digits, or can be the text _HLFDS_
* Call: Any number of letters (A-Z, case insensitive), numbers, or slashes (/) followed by up to one space
* Class: One or two digits followed by one or two letters (case insensitive) followed by up to one space
* Section: Two or three letters (case insensitive) followed by up to one space
* Operator: Any number of letters (A-Z, case insensitive) or numbers, followed by up to one space

You might ask yourself, "why is a trailing space allowed for most entries?" This is because, at least on Android devices, a trailing space will often be added automatically when the users puts data into a field. Before the server records the log entry into the database it automatically trims trailing spaces from callsign, class, section, and op fields.