To deploy Alist on ASUSWRT and use with APM:

## Environment

ASUS Router (TUF5400) + external storage (installed asus-merlin)

## Install AList

The architecture for ASUSWRT is [alist-linux-musleabi-armv7m.tar.gz](https://github.com/AlistGo/alist/releases/download/v3.57.0/alist-linux-musleabi-armv7m.tar.gz)

## domain

freedns.afraid.org is suffice

## HTTPS

first install nginx on router;

then ensure the public ip port is open (for spectrum ALL is open by default)

set admin webport in ASUS router to something not 80 and 443

listen to 80 (and 443 later) in nginx; restart

then use port forwarding to forward 80 and 443 to internal 80/443

ensure ports are open to external clients

use acme.sh --server letsencrypt -nginx 

add acme.sh cronjob to ASUSWRT /jffs/scripts/post-mount

## AList settings

enable guest access

enable password via settings -> meta -> password

## APM settings

put password in settings -> alist creds

copy and paste Alist URL should now work