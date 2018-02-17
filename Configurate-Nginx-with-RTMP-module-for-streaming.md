
Put this code to **nginx.conf**:

    rtmp {
        server {
            listen 1935;
            application myapp {
                live on;
                
                on_play http://tornado_server_IP:8888/stream/auth;
                on_publish http://tornado_server_IP:8888/stream/auth;
                
                notify_update_timeout 10s;
                on_update http://tornado_server_IP:8888/stream/update;
                on_done http://192.168.100.102:8888/stream/done;
            }
        }
    }
