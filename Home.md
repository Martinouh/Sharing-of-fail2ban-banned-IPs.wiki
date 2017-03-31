# Welcome to the Sharing-of-fail2ban-banned-IPs wiki!

This set of php script allows you to share IPs banned by fail2ban across multiple servers who are running fail2ban.

### Quick example

Let's say that you're maintaining 3 servers, each one of them running fail2ban; 

1. Server A
1. Server B
1. Server C

I try to log 3 times on the "Server A" and I fail, my IP will be banned for 10m on the "Server A" (which depend of your fail2ban configuration). 

But I can still try to log in on the "Server B" or "Server C".

This method will help you to ban that IP on the "Server B" and "Server C" as well as the "Server A".

## How it works

This method is working via a database, every time that a fail2ban will ban an IP it will automatically add this IP to the database, so that the others servers can retrieve this IP and ban it.

The servers are checking every minute via a cron job if there're IPs in the database to be banned.

When the IP address is release by fail2ban, this will as well remove that IP from the database, to not keep a database with thousands of rows (this action is done by the server that has banned the IP).

## Installation

First i'm assuming that you already have a fail2ban running on your servers, if not;
```
 sudo apt-get update
 sudo apt-get install fail2ban
```
