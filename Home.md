# Welcome to the Sharing-of-fail2ban-banned-IPs wiki!

This set of php script allows you to share IPs banned by fail2ban across multiple servers who are running fail2ban.

### Quick example

Let's say that you're maintaining 3 servers, each one of them running fail2ban; 

1. Server A
1. Server B
1. Server C

I try to log 3 times on the "Server A" and I fail, my IP will be banned for 10m  on the "Server A" (which depend of your fail2ban configuration). 
But I can still try to log in on the "Server B" or "Server C".


