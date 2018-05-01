## What is Netcat ?
Netcat is sometimes abbreviated as "nc" and also as known as "swiss army knife" for hacking. Netcat is a networking utility for writing and reading through TCP and UDP connection. The original netcat was a Unix program which was issued in 1996. Usually, netcat is used as both a standalone program (for networking debugging or investigation tool) and a dependable back-end since it can be used directly driven by other programs and scripts.

## Command Line Cheat Sheet
usage: `nc [ option ] [ host ] [ port ]`<br><br>
General Option:
* Use IPv4 addressing: `nc -4 [ option ] [ host ] [ post ]`
* Use IPv6 addressing: `nc -6 [ option ] [ host ] [ post ]`
* UDP connection: `nc -u [ option ] [ host ] [ post ]`
* Listen for an incoming connection: `nc -l [ option ] [ host ] [ post ]`
* No DNS lookup: `nc -n [ option ] [ host ] [ post ]`
* Use specific source port: `nc -p [ source port ] [ option ] [ host ] [ post ]`
* Use source IP: `nc -s [ source IP ] [ option ] [ host ] [ post ]`
* Set timeout: `nc -w [ timeout ] [ option ] [ host ] [ post ]`
* Show verbose output: `nc -v [ option ] [ host ] [ post ]`