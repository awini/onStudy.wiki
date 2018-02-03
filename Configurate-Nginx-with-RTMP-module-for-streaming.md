
Put this codec to **nginx.conf**:

    rtmp {
        server {
            listen 1935;
            application myapp {
                live on;
            }
        }
    }
