# Caddy Server

This section explains how the caddy server works in conjunction with the dockerfile to run the project.

After a sucessfull clone of the project ensure that you have **`docker`** and **`docker-compose`** installed in your system.

For this project you will need to have docker with root access installed in your system.

To run the project after installation of the `docker-compose` 

```bash
sudo docker-compose up -d
```

After running the command and the images have been sucessfully built , wait for **`3 minutes`** for the backend to initialize itself. It takes long for the backend service to initalize.



For the **`caddy-server`** , the caddy binary must be built with **`xcaddy`** and **`rate-limiter`** module as show in the below **`Dockerfile`** configuration snapshot.

![](/home/aaron/Desktop/social_network.wiki/caddyfile-docker.png)



This is the snapshot of the entire caddy-server configuation file.

![](/home/aaron/Desktop/social_network.wiki/caddyfile.png)

**`80`** is the default port used by the web

**`443`** is the default for web certificates used by **`https`**

**`reverse-proxy`** - for channelling all the traffic to that particular endpoint.

**`handle`** is a keyword for handling requests sent to the **`caddy-server`**

- The keyword may be followed by path i.e /api/register. This tells caddy server on how to route traffic when that endpoint is requested.

- handle without the path means that all requests will be proxied to that particular endpoint.

**`file_server`** is used for serving static files served by **`NextJS`**



**`/api/*`** - All traffic to this endpoint will be routed reversed proxied to the `backend_api`

### Rate-Limiter

![](/home/aaron/Desktop/social_network.wiki/rate-limiter.png)

**`rate-limit`** is a keyword for ratelimiting requests sent to the endpoint **`/api/login`** 

For every ip trying to access the server in a window of **`5 minutes`** can only send **`5 requests`**

**`${BACKEND_API}`** is a parsed environment variable from the `docker-compose.yml`   



### **Docker-Compose**

![](/home/aaron/Desktop/social_network.wiki/docker-compose.png)



**`build`** Directs the docker of where to build from and what file to build from.

**`ports`** configures the ports which the image will use while running

**`depends_on`** - which docker image will the image depend on

**`volume`** for monting the caddy config file wich the caddy-server will use

**`environment`** sets the environment variables in the built image to be used.
