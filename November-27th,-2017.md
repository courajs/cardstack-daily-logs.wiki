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

