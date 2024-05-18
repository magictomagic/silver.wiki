`cd /etc/nginx/conf.d`
`/etc/init.d/nginx restart`

```nginx
server {
            listen 8443 ssl;
            listen [::]:8443 ssl;
            server_name router.magictomagic.com;

            ssl_certificate /etc/acme/magictomagic.com/fullchain.cer;
            ssl_certificate_key /etc/acme/magictomagic.com/magictomagic.com.key;

            ssl_session_timeout 10m;
            ssl_ciphers HIGH:!aNULL:!MD5;
            ssl_prefer_server_ciphers on;

            location / {
                proxy_pass http://localhost:80;
        		proxy_set_header Host $host;
        		proxy_set_header X-Real-IP $remote_addr;
        		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        		proxy_set_header X-Forwarded-Proto $scheme;
            }
}

server {
    	listen 8443 ssl;
    	listen [::]:8443 ssl;
    	server_name nas.magictomagic.com;
    	
    	error_log /var/log/nginx/nas.magictomagic.com.error.log debug;

    	ssl_certificate /etc/acme/magictomagic.com/fullchain.cer;
    	ssl_certificate_key /etc/acme/magictomagic.com/magictomagic.com.key;
    	client_max_body_size 25000m;

		charset utf-8;

    	send_timeout 600s;
    	keepalive_timeout 600s;

    	ssl_session_timeout 10m;
    	ssl_ciphers HIGH:!aNULL:!MD5;
    	ssl_prefer_server_ciphers on;
    # 开启sendfile
    	sendfile on;

    # 开启tcp_nopush
    	# tcp_nopush on;
    	
    	# 防止缓存不一致
    	open_file_cache off;

    # 设置output_buffers
    	# output_buffers 1 2000m;
    	
    	location / {
    		dav_methods PUT DELETE MKCOL COPY MOVE;
            dav_ext_methods PROPFIND OPTIONS;
    		dav_access user:rw group:rw all:r;
    		create_full_put_path  on;
    		
        	proxy_pass http://192.168.1.56:8080;
        	# proxy_set_header Host $http_host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        	proxy_set_header X-Forwarded-Proto $scheme;
        	
        	proxy_read_timeout 600s;
        	proxy_connect_timeout 600s;
        	
        	set $fixed_destination $http_destination;
			if ( $http_destination ~* ^https(.*)$ ) {
    			set $fixed_destination http$1;
			}
			proxy_set_header Destination $fixed_destination;
			proxy_set_header Host $http_host;
			
			add_header Content-Type 'text/html; charset=utf-8';
    	}
}

server {
    	listen 8443 ssl;
    	listen [::]:8443 ssl;
    	server_name nas-gui.magictomagic.com;

    	ssl_certificate /etc/acme/magictomagic.com/fullchain.cer;
    	ssl_certificate_key /etc/acme/magictomagic.com/magictomagic.com.key;

    	ssl_session_timeout 10m;
    	ssl_ciphers HIGH:!aNULL:!MD5;
    	ssl_prefer_server_ciphers on;
    	
    	location / {
    		proxy_http_version 1.1;
			proxy_set_header Upgrade $http_upgrade;
			proxy_set_header Connection $http_connection;
			
        	proxy_pass http://192.168.1.56:80;
        	proxy_set_header Host $http_host;
        	proxy_set_header X-Real-IP $remote_addr;
        	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        	proxy_set_header X-Forwarded-Proto $scheme;
    	}
}


server {
    listen 8443 ssl;
    listen [::]:8443 ssl;
    server_name pve.magictomagic.com;

    ssl_certificate /etc/acme/magictomagic.com/fullchain.cer;
    ssl_certificate_key /etc/acme/magictomagic.com/magictomagic.com.key;

    ssl_session_timeout 10m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location / {
    	proxy_buffering off;
    	proxy_buffer_size 4k;
    	proxy_http_version 1.1;
    	proxy_set_header Upgrade $http_upgrade;
    	proxy_set_header Connection "upgrade";
    	proxy_pass_header authorization;
    
        proxy_pass https://192.168.1.4:8006;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
            listen 8443 ssl;
            listen [::]:8443 ssl;
            server_name v2ray.magictomagic.com;

            ssl_certificate /etc/acme/magictomagic.com/fullchain.cer;
            ssl_certificate_key /etc/acme/magictomagic.com/magictomagic.com.key;

            ssl_session_timeout 10m;
            ssl_ciphers HIGH:!aNULL:!MD5;
            ssl_prefer_server_ciphers on;

            location / {
                proxy_pass http://192.168.1.2:2017;
        		proxy_set_header Host $host;
        		proxy_set_header X-Real-IP $remote_addr;
        		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        		proxy_set_header X-Forwarded-Proto $scheme;
            }
}


```