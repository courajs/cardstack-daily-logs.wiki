Setting up rocket.chat instance for cardstack community

I'm sort of combining a few different versions of the setup instructions
- https://rocket.chat/docs/installation/manual-installation/ubuntu/snaps
- https://rocket.chat/docs/installation/paas-deployments/aws#5-configure-nginx-web-server-with-tls-ssl

https://caddyserver.com seems so sick, automatic fetching of lets encrypt certs

But, we want to get an EV cert for the green padlock. So, we want to do things in a way that it's easy to swap in. So, I'll be using an AWS load balancer and their ssl key infrastructure, so we can upload the key and then just swap it into the load balancer.

So, the chat server will only handle http requests.

The load balancer will be accessible publicly, but the actual server shouldn't be.

But, we do want the server to redirect to https. We can use the X-Forwarded-Proto or whatever header: http://docs.aws.amazon.com/elasticloadbalancing/latest/classic/x-forwarded-headers.html#x-forwarded-proto

When that is present, and "http", it means the original client tried accessing via http. We'll redirect those.

I guess I'll use nginx.

Welp, I figured out how to get nginx to redirect forwarded http traffic -> https, but serve forwarded https or local http:
```
# /etc/nginx/sites-available/rocket-server
server {
  listen 80 default_server;

  if ($http_x_forwarded_proto = "http") {
    return 301 https://$host$request_uri;
  }

  location / {
    proxy_pass http://localhost:3000;
  }
}
```

But, I couldn't get the AWS load balancers & security groups configured to actually send traffic properly. So, I'm falling back to directly exposing the instance, and using the recommended (awesome) Caddy server with auto-lets-encrypt.

Nginx is still installed on the box, but disabled. I could re-enable with `sudo systemctl enable nginx`, but I disabled to avoid it fighting with Caddy.

