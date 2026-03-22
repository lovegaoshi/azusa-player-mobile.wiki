To deploy Alist on ASUSWRT and use with APM

## Environment

ASUS Router (TUF5400) + external storage (has asus-merlin installed)

## Install AList

The architecture for ASUSWRT is linux-armv7: [alist-linux-musleabi-armv7m.tar.gz](https://github.com/AlistGo/alist/releases/download/v3.57.0/alist-linux-musleabi-armv7m.tar.gz)

## domain

freedns.afraid.org would suffice; other providers with auto SSL validation would be easier

## HTTPS

first install nginx on router

then ensure the public ip port is open (for spectrum ALL is open by default)

set admin webport in ASUS router to something not 80 and 443

listen to 80 (and 443 later) in nginx; restart

then use port forwarding to forward 80 and 443 to internal 80/443

ensure ports are open to external clients (if they cant be opened try turning OFF the firewall)

use 'acme.sh --server letsencrypt  --issue --nginx -d {site} --certhome {somehome}' 

note here ASUSWRT's NVRAM resets on reboot so --certhome is needed to write the certs to /mnt instead of /root

add acme.sh cronjob to ASUSWRT /jffs/scripts/post-mount

set the fullchain key as SSL cert in nginx, not the site one

## AList settings

enable guest access

enable password via settings -> meta -> password

site (sub-URL) can be set in alist/data/config.json's site field and nginx 

## APM settings

put password in settings -> alist creds

copy and paste Alist URL should now work
