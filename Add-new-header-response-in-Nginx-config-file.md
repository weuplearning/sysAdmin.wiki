Ex : To add HSTS header in all nginx files :  

`sudo sed -i '/add_header X-Frame-Options "sameorigin";/ a\  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";' /etc/nginx/sites-enabled/*`
