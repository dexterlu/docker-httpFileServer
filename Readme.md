# Readme
To set up an HTTP file server using Docker Compose, one can leverage existing Docker images designed for this purpose, such as the official Apache HTTP Server (httpd) image or Nginx.

Here's an example using the httpd image:

**Create a docker-compose.yaml file:** In your project directory, create a file named docker-compose.yaml with the following content:
```yaml

    version: '3.8'
    services:
      fileserver:
        image: httpd:2.4
        container_name: my-http-fileserver
        ports:
          - "8080:80"
        volumes:
          - ./shared-files:/usr/local/apache2/htdocs/
```

- version: '3.8': Specifies the Docker Compose file format version.
- services:: Defines the services (containers) that make up your application.
- fileserver:: The name of your service.
- image: httpd:2.4: Uses the official Apache HTTP Server image, version 2.4.
- container_name: my-http-fileserver: Assigns a custom name to the container for easier identification.
- ports: - "8080:80": Maps port 8080 on your host machine to port 80 inside the container (the default HTTP port for Apache).
- volumes: - ./shared-files:/usr/local/apache2/htdocs/: Mounts the shared-files directory from your host machine into the container's /usr/local/apache2/htdocs/ directory. This is where Apache serves files from.

**Create the shared-files directory:** In the same directory as your docker-compose.yaml file, create a new directory named shared-files. Place any files you want to serve via HTTP inside this directory.

**Start the file server:** Open your terminal, navigate to the directory containing docker-compose.yaml, and run:
```bash
docker-compose up -d
```

docker-compose up: Starts the services defined in your docker-compose.yaml.
-d: Runs the containers in detached mode (in the background).

**Access the file server: ** Open your web browser and navigate to http://localhost:8080. You should see a directory listing of the contents of your shared-files directory, or the index.html file if one exists within that directory.

To stop and remove the containers, run:

```bash
docker-compose down
```
