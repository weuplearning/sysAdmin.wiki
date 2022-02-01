Ex : To add HSTS header in all lB0 nginx files :  

`ssh lb0`

`sudo sed -i '/add_header X-Frame-Options "sameorigin";/ a\  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";' /etc/nginx/sites-enabled/*`
