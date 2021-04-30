Assemble materials. 

* Raspberry Pi and micro SD card loaded with the latest Rasbpian image
* VPS (Virtual Private Server. I'm using a Linode at $5/mo. Other providers: Digital Ocean)
* Custom domain (or subdomain) and DNS configuration access (I'm using Gandi.net)

## Point the domain to your VPS 

Create a new A record for your domain (or subdomain) and point it to the IP address of your VPS. 

## Install earthstar-pub

Follow the instructions 

## Create a proxy server on your Pi

New folder 
npm init, i guess 
npm i greenlock-proxy --save
touch proxy.js 
copy and paste sample code into proxy.js 
modify it to hold your email address and info
i left `staging: true` for now
run it `node proxy.js`

## SSH tunnel from your Pi to your VPS 

ssh root@your.domain.com -R 443:localhost:443 -N
it will ask you for root's password, which you made when you created the Linode/VPS

you also have to do 80 so the Let's Encrypt authority can issue a challenge to 80

ssh root@your.domain.com -R 80:localhost:80 -N

then try to hit your.domain.com

it should ask you a bunch of questions and ask if you want to generate staging certs
