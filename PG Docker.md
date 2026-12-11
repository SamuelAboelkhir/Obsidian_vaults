---
tags: 
- Other
MOC: Programming
Course: "https://www.boot.dev/courses/learn-docker"
---
[[_0000 Home|Home]] | [[_0006 Programming MOC|Back to Programming MOC]] | [[PG Other index|Back to index]]

# What is this thing?
- Well, docker is basically a kind of lightweight VM that allows us to run code inside a "container", which is basically an isolated environment that can let you run an app that maybe isn't supported on your own OS with its dependencies and environment variables all packaged in the container
- Docker images have hubs just like code and apps have hubs (Github, Gitlab, etc), docker has [Docker hub](https://www.docker.com/products/docker-hub/) as well as AWS ECR, GCP Artifact Registry and Azure Container Registry
- Now, lets get back to containers and virtual machines
- Docker also requires the "Docker server" or "Docker Daemon" to be running and listening to requests from the desktop app. If they're not running nothing else will work
#### Virtual machines
- Virtual machines are great as they allow us to have an entire 2nd OS running on your machine, problem is, they're really slow, taking even longer than a physical machine to boot up
- Depending on the underlying technology, hypervisor can be installed on the bare metal, and each guest VM will be running on the machine directly, or hypervisor will be running on top of a host OS, and the VMs will be running on top of the host OS
![[VM_architecture.png]]
#### Containers
- They offer 90% of the benefits of a VM while being super fast and lightweight
- Containers can boot up in seconds, while a VM can take minutes
- VMs virtualize the entire hardware, and emulate what a physical computer does at a low level while containers virtualize at the OS level
- Containers gives the impression that they have isolated operating and filesystems, while in reality they share a lot of resources, however, they share them securely through namespaces
- The fact containers virtualize at the OS level, means that they share the host kernel, and generally speaking, you can't have a windows docker run on a linux machine for example. However, that's only because linux uses docker natively, but you can still have a wine or a VM acting as a compatibility layer inside a container which would run the windows or mac app inside just fine
![[Containers_architecture.png]]
# Images
- An image is a read-only blueprint, or kinda like a class. It's meant to define the container, and the containers are then like objects or instances of the class
- Containers though are read-write and you can change them
#### Running a container
```zsh
docker run -d -p hostport:containerport namespace/name:tag
```
- `-d`: Run in detached mode (doesn't block your terminal)
- `-p`: Publish a container's port to the host (forwarding)
- `hostport`: The port on your local machine
- `containerport`: The port inside the container
- `namespace/name`: The name of the image (usually in the format `username/repo`)
- `tag`: The version of the image (often `latest`)
- Docker has many commands and honestly, a decent help menu that you can access with `docker --help`
- Other useful commands are:
	- `docker stop`: Stops a container safely by issuing `SIGTERM`
	- `docker kill`: Stops a container forcefully by issuing `SIGKILL`
- You can also have multiple containers running at the same time, made from different images, or the same image, which is useful if you need to limit the number of users capable of interacting with one instance of your backend (1 container) and so that you can automatically create new containers during CICD to spread the load
# Volumes
- Just like running an app and declaring variables inside of it, where the variables are cleared from memory at the end of the run, docker containers don't persist their data. They do as long as they exist at least, but if you remove a container, all of its data will be lost
- In order to prevent this, you can create a volume, which is basically just a path on the host machine (an empty folder) that you can map to a path on the docker filesystem where the app in docker saves its data, then the data will be saved on the host machine too, and other containers can also use the same volume and see this data
- It's basically like having an old playstation 2, where the image is the game disc, the container is a running instance of the game, and the volume is the external memory you used to save your progress
# Exec
- You can also run commands inside the container if needed using the `docker exec`command, for example `docker exec <CONTAINER_ID> ls`
- You can also have an open terminal session with `docker exec -it <CONTAINER_ID> sh or /bin/sh` where:
	- `-i`: interactive exec
	- `-t`: TTY (teletypewriter) interface, which just means terminal really
- You can execute commands without entering the container by adding `-c "<command"` after the `-sh` argument
- You can pass a `--user <username>` after the `exec` argument to enter the container as a specific user
# Networking
- Usually when you run a container it will have external network access by default, however, sometimes, that's not desirable. You may not want the container to have internet access if:
	- You're running 3rd party code that you don't trust, and it shouldn't need network access
	- You're building an e-learning site, and you're allowing students to execute code on your machines
	- You know a container has a virus that's sending malicious requests over the internet, and you want to do an audit
- In this case, you can use the `--network none` flag to isolate the container
#### Load Balancers
- Normally, one container, especially one that's hosting the backend of a popular high traffic service, can't handle all that traffic on its own, and as mentioned in [[#Running a container]] you can spread the load over multiple containers
- Spreading the load is a task delegated to a "load balancer" which receives the request, and then forwards it to one of the running containers
- Now, normally load balancers are actual servers that balances the load over multiple other servers all hosting the same app (they're basically copies of each other) via a load balancing strategy like "round robin" where you just go in a repeating loop, server 1, 2, 3 then again 1, 2, 3 and so on, or a more sophisticated approach where the balancer checks actual resource utilization on the server (memory and CPU) and forwards the request to the least overwhelmed server
- It's possible to apply this idea though to anything that counts as a separate computer, so full physical servers, VMs, or even containers
#### Custom Network
- A bridge allows us to establish communications between our containers while still keeping them isolated
- To try out load balancing we used [Caddy](https://hub.docker.com/_/caddy) and made 2 docker containers using 2 index.html files
	- `docker run -d -p 8881:80 -v $PWD/index1.html:/usr/share/caddy/index.html caddy`
- The system we then built made sure that our application servers are hidden within this custom network, and only the load balancer was exposed to the actual host machine, so we could only access the applications via the load balancer itself
- Then to create the network `docker network create caddytest`
- To attach our containers and have them exposed to the load balancer only, we had to remove the old containers and make new ones, because `-p` can't be modified
- The new command was `docker run -d --network caddytest --name caddy1 -v $PWD/index1.html:/usr/share/caddy/index.html caddy`
- Now, that we have the custom bridge network, we can make the load balancer
- To do so, we need a "Caddyfile" to tell caddy how to do its load balancing (round robin in our case)
```
localhost:80

reverse_proxy caddy1:80 caddy2:80 {
	lb_policy       round_robin
}
```
- This file tells caddy:
	- Run on localhost:80
	- Round robin incoming traffic to `caddy1:80` and `caddy2:80`
- The load balancer will be created with `docker run -d --network caddytest -p 8880:80 -v $PWD/Caddyfile:/etc/caddy/Caddyfile caddy`
- Hurray, now when we go to `localhost:8880` and refresh we keep getting alternating responses from both servers
# Dockerfiles
- Dockerfiles function like shell script as they run from top to bottom
- They're basically "Infrastructure as Code (IaC)" for an image
- Using dockerfiles, we wont need to manually install dependencies on the server, just add the dockerfile into source control and build it automatically
## Commands
### Dockerizing [[PG Go Main|Go]]
- The base image is selected with the `FROM` command
	- `FROM debian:stable-slim`
- You can also make the container run a command upon running with `CMD`
	- `CMD ["echo", "hello world"]`
- Then to build the dockerfile `docker build . -t helloworld:latest`
	- `-t` is used to give images a name and tag, so in our case, the image will be called helloworld:latest, where helloworld is the name and latest is the actual tag
	- This way we can keep track of the image, and its version
- Note, this dockerfile created a container that runs a single command and exists, this is not a running server
- We built a go server but I will cover that later in a go note file instead
- The next command is `COPY` which we used to specify to docker that when building the image, it needs to copy over the binary of the go server
	- Apparently we could have also used `ADD` which has extra functionalities that `COPY` doesn't have
- So the final outcome was
```dockerfile
# Pulls a lightweight debian OS as our base image
FROM debian:stable-slim 
# Copies over the server binary and adds it in /bin/
COPY goserver /bin/goserver
# Runs the server binary upon starting the container
CMD ["/bin/goserver"]
```
- We then built the image with `docker build . -t goserver:latest`
- And created a container with `docker run -p 8010:8010 goserver`
- We can also add environment variables to the image with `ENV`, but we need to do that before running the server
```dockerfile
FROM debian:stable-slim
COPY goserver /bin/goserver
# Sets a port env variable
ENV PORT=8991
CMD ["/bin/goserver"]
```
- The [[PG Go Main|Go]] server is configured to use the "PORT" variable from the OS environment, so it will use any "PORT" value that we set as its port
### Dockerizing [[PG Python main|Python]]
- Unlike [[PG Go Main|Go]] which was super easy to dockerize since it's a compiled language that like [[PG C Main|C]] just gives us a binary to run, [[PG Python main|Python]] is interpreted, and we would need the [[PG Python main|Python]] interpreter as a dependency
- For that we can use `RUN`
	- `RUN` will execute any command passed to it to create a new layer on top of the current image, which is then used in the next step in the Dockerfile
	- This is unlike `CMD` which executes commands once the container is actually running
	- `RUN` can work in two forms:
		- Shell form: `RUN [OPTIONS] <command>`
		- Exec form: `RUN [OPTIONS] ["<command>", ...]`
- The `debian` base image we use doesn't have any package repos, so we have to first use `RUN apt-get update`, then `RUN apt-get install python3 -y` to get python
	- `-y` means assume yes to all prompts
	- Also, we could have also said
```dockerfile
# EOT and EOF are identical, you can even say BANANA, as long as the label after << matches the end then you're good
RUN <<EOT
apt-get update
apt-get install python3 -y
EOT
```
- The Problem with the above method though is that docker can actually cache repeated commands, but here it will cache the update and install under the same key, so if you want to change the `apt-get install` part, you'll also need to redo the `apt-get update` part, so it's best to keep them separated with two `RUN` commands
- BUUUT, if we separate them like in the above example, that can cause cache poisoning
## Multi-Stage Builds

If a Dockerfile is _infrastructure as code_, why are we still building `goserver` on our laptops? Three months from now, I'd rather find the build command in the Dockerfile than have to remember it myself.

With a [multi-stage build](https://docs.docker.com/build/building/multi-stage/), one Dockerfile does both jobs. Each `FROM` starts a stage. The first stage uses the [official Go image](https://hub.docker.com/_/golang) to compile `goserver`. The second stage produces the image we ship. It starts from Debian and copies only the executable from the first stage, so the final image doesn't contain the Go compiler or the source code.

Now when you edit `main.go`, one `docker build` command compiles the updated source and packages the binary.

### Assignment

1. In your `goserver` directory, add this stage to the top of your `Dockerfile`. `AS builder` gives it a name the second stage can refer to.
    ```dockerfile
    FROM golang:latest AS builder
    COPY go.mod main.go /src/
    RUN cd /src && go build -o goserver .
    ```
    `RUN` uses the same `go build` you use to build on your laptop.
2. In the second stage, replace the `COPY` instruction so it reads the `goserver` binary from the build stage.
    ```dockerfile
    FROM debian:stable-slim
    COPY --from=builder /src/goserver /bin/goserver
    ENV PORT=8991
    CMD ["/bin/goserver"]
    ```
3. Build the image.
    ```sh
    docker build . -t goserver:latest
    ```
4. If an earlier `goserver` container is still using port `8991`, stop it. Then run a new container from the image:
    ```sh
    docker run -p 8991:8991 goserver
    ```
5. Visit `http://localhost:8991` and confirm the server responds with `Hello from Docker! I'm a Go server.`
6. Stop the container with Ctrl+C.
7. Add `"runtime"` to the existing `import` block in `main.go`. We'll use [`runtime.Version()`](https://pkg.go.dev/runtime#Version) to report which version of Go built the server.
8. Update `handlePage` to display the Go version used by the builder below the original greeting:
    ```go
    func handlePage(w http.ResponseWriter, r *http.Request) {
    	w.Header().Set("Content-Type", "text/html")
    	w.WriteHeader(200)
    	page := fmt.Sprintf(`<html>
    <head></head>
    <body>
    	<p> Hello from Docker! I'm a Go server. </p>
    	<small>Built with %s</small>
    </body>
    </html>
    `, runtime.Version())
    	w.Write([]byte(page))
    }
    ```
9. Repeat the `docker build` and `docker run` commands above. The builder stage recompiles `main.go` for you.
10. Refresh `http://localhost:8991`. You should now see `Built with go` followed by the version number below the greeting.

## `FROM scratch`

Our `goserver` image includes a Debian filesystem. How much smaller would the image be if we shipped just the executable? We'd have less data to push and pull, and no Debian packages in the final image to keep up to date.

We can build `goserver` as a [statically linked executable](https://en.wikipedia.org/wiki/Static_library) so it can serve requests without loading any shared libraries from the image.

With Docker's [`FROM scratch`](https://docs.docker.com/build/building/base-images/#create-a-minimal-base-image-using-scratch), the final stage inherits no files: no shell, no shared libraries, no Debian utilities. Our existing `COPY --from=builder` adds the only file we need in the image: `/bin/goserver`.
### Assignment

1. In the builder stage of your `goserver` Dockerfile, set `CGO_ENABLED=0` for the `go build` command. This produces a standalone binary:
    ```dockerfile
    RUN cd /src && CGO_ENABLED=0 go build -o goserver .
    ```
2. Change the final stage to start with `FROM scratch`. Build the image with a new tag:
    ```sh
    docker build -t goserver:scratch .
    ```
3. Run `docker image ls goserver` and compare the sizes of `goserver:scratch` and `goserver:latest` from the previous lesson. How much smaller is the new image?
4. If an earlier `goserver` container is still using port `8991`, stop it. Then run a new container from the image:
    ```sh
    docker run -p 8991:8991 goserver:scratch
    ```
5. Visit `http://localhost:8991` and confirm the server still responds with `Hello from Docker! I'm a Go server.`
## Final comments
### Alpine
- A note on `Alpine` is that it uses `Musl LibC` which is a small implementation of the C standard library that a lot of languages, such as Python, Go, JS, and many many other rely on for OS level commands such as `open` and `read`, which contributes to its small size
- However, `Musl LibC` is not compatible with `GLibC` which is what most software actually uses and builds against, such as debian and ubuntu
- This means that apps may end up rebuilding native dependencies from scratch and just be overall slower as a cost for the smaller size
- Due to this, `slim` can be a better alternative to alpine despite its slightly larger size, as it's fully capable of using binaries as is without having to recompile them against a different version of `LibC`
- If using alpine is a must, at least make sure not to use the `--only-binary=:all` flag as it forces docker to use default binaries and not rebuild from source, which as mentioned would cause issues for alpine
- Alpine may also require you to add C's build tools for it to be able to do its required recompiling, and again, build time is larger with alpine than with `slim`
### Cache
- Remember that docker caches previous steps as long as they remain unchanged
- Introduce a change in a layer though, and you invalidate the cache for all subsequent layers
- This is an important concept, as for a language like JS, you mainly want to copy over your `package.json` and `package-lock.json` files first, then build, then copy the rest of the project
- Doing this means that we wont be rebuilding the entire app everytime a change is introduced to the code as you wont be invalidating everything starting from the very first `COPY` line, so you wont have to rebuild over and over again
#### Build cache
- Another trick with [[PG Go Main|Go]] is mounting it's build cache

When building a Go binary in docker, you may have noticed that it's fairly slower than on the machine directly. That's because Go uses cache for downloaded dependencies and build artifacts that it can reuse, saved under `~/.cache/go-build` on Linux/macOS, while the dependencies go in `~/go/pkg/mod`

So a good way to speed up builds, would be to let docker mount its own cache in the builder stage
```dockerfile
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -o goserver .
```
What happens here is that docker's `BuildKit` will create persistent storage in its own internal storage area, which i managed by the docker daemon
##### 2. Identifying Which Cache to Mount (`id`)

By default, Docker keys the cache by the `target` path. If you want separate caches or want to share one across multiple build stages, you can supply an optional `id`:

```dockerfile
RUN --mount=type=cache,id=my-go-build-cache,target=/root/.cache/go-build ...
```

BuildKit checks its internal registry for a volume labeled with that `id` (or path) and attaches it.

##### 3. What If You _Do_ Want to Use Files From Your Host Machine?

If you literally want files from your host system mounted into the build without copying them, you would use a bind mount instead:

```dockerfile
RUN --mount=type=bind,source=.,target=/src ...
```

However, sharing compiler caches directly between your host machine and a Linux container is generally avoided because:

- File paths, user permissions, and host architectures may differ.
- Host-to-VM file sharing (on macOS/Windows) is much slower than Docker's native internal storage volumes.
### Separate the build stage from the runtime stage
- This wont matter if you only copy already built binaries into the container really, but consider this following docker file
```dockerfile
FROM golang:alpine as builder
WORKDIR /build
COPY . .
RUN go build -o /app .

FROM alpine
COPY --from=builder /app /bin/app
CMD ["/bin/app"]
```
- In the above file, we used golang:alpine to build our app, but instead of keeping it in the final container, we then created another base image, and only copied the built binary inside of it so that we wont also keep Go's toolchain with us needlessly and wasting space
- We could have conserved even more space, by using `FROM scratch` where scratch is a special docker image that basically has nothing, it's completely empty and very small, so no shell, or tools, or anything, but can run a statically linked binary perfectly fine. A dynamically linked binary requiring shared libraries may be another story though
- Although, distroless images are arguably more useful, even if they're larger, because they provide a minimal runtime environment with things that applications commonly need, such as CA certificates and a non-root user, while still omitting shells and most general-purpose OS utilities, that's otherwise missing in scratch
### Stages
- It's possible to have multiple `FROM` statements as seen in the above example, and each one is called a stage
- You can have as many stages as you want, and by default the last one becomes the actual image
- We can actually pick a stage if we want though
```dockerfile
FROM golang:alpine AS builder

FROM alpine AS production
COPY --from=builder /app /app

FROM golang:alpine AS development
COPY --from=builder /app /app
```
```bash
docker build --target production .
```
- or
```bash
docker build --target development .
```
### Digest hash
- Using `docker buildx imagetools inspect node:26-slim` can show the digest hash of the image
- It's usually better to add that digest to the image tag to make sure you're always using the same version, as tags may be made to point at different images
- For example the `latest` tag always point at the latest image, so it's not exactly consistent
```dockerfile
FROM node:26-slim@sha256:4ebb5ace66f15a24c14c492e01a8beeed4fddf970a856109f5126e703e5fe503
```
### Droast
- This is just a good CLI tool that lints dockerfiles, pointing out mistakes, and roasting you for making them along the way 😅
# Debugging
- `docker logs [OPTIONS] CONTAINER` is the command you use to see what's happening in your container as long as it's running in detached mode `-d`
- You can also pass a command to the container to run as you're running it with `sh -c`
	- `docker run -d --name logdate alpine sh -c 'while true; do echo "LOGGING: $(date)"; sleep 1; done'`
	- Here we passed a shell script to the container that will print the current time every second
- Adding the `-f` flag to the logs command lets you follow it in real time, otherwise you only get the most recent logs
- You can also specify the logs you want to see with commands like `--tail`
- You can also check your container's resource utilization `docker stats [OPTIONS] [CONTAINER...]`
- To try this out, we used the "stress-ng" image which artificially uses a lot of resources both CPU and memory
	- `docker run -d --name cpu-stress alexeiled/stress-ng --cpu 2 --timeout 10m`
- Also, note that docker flags end before the image name, so after `alexeiled/stress-ng` these are image specific arguments that we're passing to it so that it can use them to generate the container
- `docker top CONTAINER [ps OPTIONS]` shows the processes running inside a container
	- the `C` column is for CPU usage
- `docker run` also has flags for limiting resource usage in a container
	-  `--memory`: Limit the memory available to the container
	- `--cpus`: Limit the CPU shares available to the container
# Publishing
- You can push a docker image to docker using `docker push USERNAME/image`
- Note that your hub username is your namespace
- Inside your namespace you'll find your repositories whose name should normally be image:tag by convention, so a full name would be namespace/image:tag
- You can also use `docker pull USERNAME/image` to pull an image
- Docker by default gives your image the "latest" tag if you don't specify a tag yourself
- You normally want to add versions using [semantic versioning](https://semver.org) to your images which helps in deployment pipelines as you can then set the production server to always pull the latest version
- Here is an image of boot.dev's deployment pipeline
![[deployment-pipeline.png]]
- By convention, you should use semantic versioning when making new versions of your image or app, but also create a latest image that points to the most up to date version
- As an example from boot.dev's own workflow
```zsh
docker build -t bootdotdev/awesomeimage:5.4.6 -t bootdotdev/awesomeimage:latest .
docker push bootdotdev/awesomeimage --all-tags
```
# The Deployment Process (as an example)
1. The developer (you) writes some new code
2. The developer commits the code to Git
3. The developer pushes a new branch to GitHub
4. The developer opens a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) to the `main` branch
5. A teammate reviews the PR and approves it (if it looks good)
6. The developer merges the pull request
7. Upon merging, an automated script, perhaps a [GitHub action](https://docs.github.com/en/actions), is started
8. The script builds the code (if it's a compiled language)
9. The script builds a new docker image with the latest program
10. The script pushes the new image to Docker Hub
11. The server that runs the containers, perhaps a [Kubernetes](https://kubernetes.io/) cluster, is told there is a new version
12. The k8s cluster pulls down the latest image
13. The k8s cluster shuts down old containers as it spins up new containers of the latest image

# Docker compose
- If you want to expose a container's network to your host network, you can add the following parameter under the `services` field
```yml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```
- You may need to make sure whatever port on localhost that you want to reach from the container is listening on all ports, as if it's just listening on `127.0.0.1` then it will only be reachable from localhost

Earlier, we built a Caddy setup with web servers and a reverse proxy. It worked well in Docker, but it took a fair bit of setup: three containers, a shared network, and several file mounts. That's a lot to keep track of when you manage each piece manually.

Fortunately, there's a better way: [Docker Compose](https://docs.docker.com/compose/intro/compose-application-model/). Compose lets us describe a multi-container application, along with its networking, storage, and configuration, _in a single YAML file_. Then we can spin the whole stack up or tear it down with one `docker compose` command.

For deploying a complex, production application stack to the internet, you'll probably reach for [Kubernetes](https://kubernetes.io/) rather than Docker Compose. Compose isn't meant to replace a full orchestrator, but it _is_ a great fit for running multi-container setups locally on your own machine.

> [!QUOTE] If you're interested in learning about Kubernetes, we also have [a course on that](https://www.boot.dev/courses/learn-kubernetes).

In this chapter, we'll cover the basics of Docker Compose: how to write the `compose.yaml` file that declares a setup, and the main principles and gotchas to keep in mind when designing applications this way.

## Dockerfile vs. `compose.yaml`

One of the most important things to understand about Docker Compose is that it does _not_ replace the `Dockerfile`. A `Dockerfile` defines how to **build** a single image. With Compose, you'll still write a `Dockerfile` for any custom image your setup needs.

> [!INFO] If you want to use an _off-the-shelf_ Docker image like `caddy` in a Compose setup, you don't need a `Dockerfile` for it. We'll show how this works a bit later.

Instead of replacing Docker primitives, Compose adds a `compose.yaml` file on top. That file declares how to **run and connect** all the pieces of a multi-container setup – containers, networks, volumes – so you can treat the whole stack as one system.

`compose.yaml` also gets added to version control alongside your `Dockerfile`s and app code. That makes it easy for anyone who clones the repo to use the same setup.

# Services

Docker Compose refers to the various things that run in a given stack as [**services**](https://docs.docker.com/reference/compose-file/services/). For our purposes, that basically means each **container** that we run will be represented by a service. Here's a basic example:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
  cache:
    image: redis
```

This declares two services, `web` and `cache`. The `web` service uses an off-the-shelf [nginx](https://nginx.org/) image for its container, and the `cache` service uses [Redis](https://redis.io/open-source/). We wouldn't need a `Dockerfile` for either of those.

`web` also has a port mapping, `8080:80`, which means that `localhost:8080` on our local machine will forward to port `80` (HTTP) in the nginx container. And there's a volume mapping, which takes `index.html` in the same directory as the `compose.yaml` file (`./`) and makes it the default `index.html` that nginx responds with. So when you visit `http://localhost:8080`, you'll see the contents of `./index.html`.

## `docker compose up`

Once you have everything defined in `compose.yaml`, you can launch it by running `docker compose up`. It'll download or build the container images and run them with whatever config values you set, like `ports` and `volumes`.

```sh
docker compose up
# Everything downloads and builds, spins up
# Command stays running; you see all events live
```

When you run this, your terminal session will stay in the `docker compose` command. That can be convenient, especially for testing, if you want to see everything that happens in the running containers. But as soon as you stop the command with Ctrl+C, _all the containers will stop_. We'll learn a way of avoiding that soon.

## Installing Docker Compose

If you installed Docker any time recently in any of the common ways – like [Docker Desktop](https://docs.docker.com/desktop/) or [OrbStack](https://orbstack.dev/) – then **you should have Compose installed already**. To verify:

```sh
docker compose version
```

> [!WARNING] For any `docker` command to work, including `docker compose`, you need to have the Docker daemon running. That usually means launching Docker Desktop.

Certain Docker installations, particularly on Linux, may not come with Compose built-in. If you're in that situation, see the [Docker Compose installation instructions](https://docs.docker.com/compose/install/).

## Assignment

In an earlier chapter, we built a stack with two Caddy web servers. **Let's recreate that, this time using Docker Compose.**

1. Ensure you have Docker Compose installed and accessible. This should print something like `Docker Compose version vN.N.N`:
    ```sh
    docker compose version
    ```
2. Create a new directory named `caddy-compose` and `cd` into it.
3. Create a `compose.yaml` file with the following contents:
    ```yaml
    services:
      caddy1:
        image: caddy
        ports:
          - "8881:80"
        volumes:
          - ./index1.html:/usr/share/caddy/index.html
      caddy2:
        image: caddy
        ports:
          - "8882:80"
        volumes:
          - ./index2.html:/usr/share/caddy/index.html
    ```
4. Create an `index1.html` file with the following contents:
    ```html
    <!doctype html>
    <title>Hello from Caddy 1</title>
    Oh, hi Mark
    ```
5. Create an `index2.html` file with the following contents:
    ```html
    <!doctype html>
    <title>Hello from Caddy 2</title>
    You're tearing me apart Lisa
    ```
6. Launch everything:
    ```sh
    docker compose up
    ```
7. Leave the `docker compose` command running. Either visit `http://localhost:8881` in a web browser, or `curl` it from another terminal session. You should get a page titled `Hello from Caddy 1`.
8. Either visit `http://localhost:8882` in a web browser, or `curl` it from another terminal session. You should get a page titled `Hello from Caddy 2`.
9. Still leave the `docker compose` command running!

_In a separate terminal_, **run and submit** the CLI tests from the `caddy-compose` directory.

# Detached Mode

Running `docker compose up` in the foreground is great when you want to watch container output live, but it ties up your terminal – and hitting Ctrl+C or accidentally closing the terminal session kills the entire stack.

Good thing `docker compose up` has a [detached mode](https://docs.docker.com/reference/cli/docker/compose/up/): add `--detach` or `-d`. This is just like how we used `docker run -d` before.

```sh
docker compose up -d
```

In detached mode, services **stay running in the background**. There are still plenty of ways to check what's running and view logs, which we'll get into in upcoming lessons.

> [!QUOTE] If you're anything like me, you'll rarely end up running `docker compose up` without `-d`. Detached is the default mode in real use.

# Default Network

A _huge_ benefit of Docker Compose is that it automatically creates a bridge network linking all the services in an application. This is called the [**default network**](https://docs.docker.com/compose/how-tos/networking/).

Services can communicate with each other by name, and we don't need to mess with `docker network create`. So if we want to take our two `caddy` servers, for example, and put them behind a load balancer (also using Caddy...), it requires very little config:

```yaml
services:
  caddy1:
    image: caddy
    volumes:
      - ./index1.html:/usr/share/caddy/index.html
  caddy2:
    image: caddy
    volumes:
      - ./index2.html:/usr/share/caddy/index.html
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

We remove the `ports` from `caddy1` and `caddy2`, making them accessible _only within the app's internal network_. Then we add a third service to act as the load balancer and expose it on port `8880`.

The only other thing we need is a tiny `Caddyfile` to tell the load balancer what to do. We can save this locally, then bind-mount it into the container at `/etc/caddy/Caddyfile`:

```caddyfile
:80

reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```

`load-balancer` can talk to `caddy1` and `caddy2` on port `80`, and it will distribute traffic between them with a [round-robin policy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#lb_policy).

> [!INFO] If you need to set up more complex custom networking in a Compose application, that's possible. But the default network is usually sufficient.

# Compose Projects

We've been using different words for the stuff that gets defined in a `compose.yaml` – like "application" and "stack." That's okay, but Docker Compose's official term for this is a **project**.

Compose groups all the containers, networks, and volumes from a `compose.yaml` file into a project, which is [named after its directory by default](https://docs.docker.com/compose/how-tos/project-name/). Our current directory is `caddy-compose`, so that's also our project name.

The project name is used in two ways:

- **Prefixing resources** so multiple Compose stacks on your machine don't collide; containers get names like `caddy-compose-caddy1-1`, and the default network is `caddy-compose_default`.
- **Scoping commands** like `docker compose ps` and `docker compose logs` to the project _in your current directory_, so you can manage one application without touching anything else running in Docker.

> [!INFO] If you want to set a different name for a Compose project, you can either add a top-level `name` field in `compose.yaml`, or use the `-p` flag when running `docker compose up`. But the directory name is usually fine.

## Checking Project Status

[`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/) lists the running containers _for this project_, along with their status and published ports:

```sh
docker compose ps
```

Unlike `docker ps`, which shows every running container on your machine, `docker compose ps` filters down to just the services defined in the current `compose.yaml`.

## Listing All Projects

If you want to see _every_ active Compose project across your machine – from any directory – use [`docker compose ls`](https://docs.docker.com/reference/cli/docker/compose/ls/):

```sh
docker compose ls
```
# Logs

Running a project in detached mode is convenient because you don't have to hold a terminal session hostage to it. The downside is that you won't necessarily see what's happening inside the containers. But there's an easy solution:

```sh
docker compose logs
```

[`docker compose logs`](https://docs.docker.com/reference/cli/docker/compose/logs/) prints the _entire terminal output_ (`stdout` and `stderr`) of _all services_ in the current project, in one combined text dump. Each line is prefixed with the name of the service that generated it. Still, it can be a lot to deal with at once.

If you add the name of a service, you can view logs for just that one:

```sh
docker compose logs load-balancer
```

## Last N Lines

Even one service can generate tons of log lines, especially if it's been running for a while. Sometimes you might just want to look at what's happened in a container _recently_ – for example, after an HTTP request fails with a `500` code.

You can tell `docker compose logs` to give you the _last N log items_ by adding the `-n` flag (long form `--tail`):

```sh
docker compose logs -n 20
docker compose logs -n 20 load-balancer
```

It works for either the combined logs or a single service.

## Timestamps

It can also help when troubleshooting a service to have log entries printed with their timestamps. Use the `-t` flag (long form `--timestamps`) for that:

```sh
docker compose logs -n 20 -t load-balancer
# Last 20 entries for load-balancer, timestamped
```

## Following Logs

Another _super handy_ feature is "follow mode," which attaches your terminal to the log stream and keeps it open so you can watch events as they happen. Just add the `-f` flag (long form `--follow`):

```sh
docker compose logs -f
docker compose logs -f load-balancer
```

Then press Ctrl+C when you're done watching.

> [!QUOTE] I use this all the time. Running a project in detached mode and then following logs when needed is the best of both worlds.

## Restarting a Service

In this assignment, we're going to make a small change to the `Caddyfile`. You might think that running `docker compose up -d` again after that would incorporate any updates. But if `compose.yaml` doesn't change, Compose won't see any need to restart the containers!

Sometimes we need to tell Compose explicitly to restart a service. Run [`docker compose restart`](https://docs.docker.com/reference/cli/docker/compose/restart/), and Caddy will read the new version of our bind-mounted `Caddyfile` when the container comes back up:

```sh
docker compose restart load-balancer
```

Note, this stops and starts a container, but it _doesn't recreate it_. If you changed any values in `compose.yaml`, then `docker compose up -d` is what you want.

## Assignment

By default, Caddy logs only startup and shutdown events – not individual HTTP requests. Adding the [`log` directive](https://caddyserver.com/docs/caddyfile/directives/log) to a `Caddyfile` makes Caddy emit JSON-formatted access logs.

**Enable HTTP access logging on `load-balancer` and inspect its logs.**

1. In your `caddy-compose` directory, update `Caddyfile` by adding `log` just above the `reverse_proxy` block:
    
    ```caddyfile
    :80
    
    log
    reverse_proxy caddy1:80 caddy2:80 {
      lb_policy round_robin
    }
    ```
    
2. Restart the load balancer service so it picks up the updated `Caddyfile`:
    
    ```sh
    docker compose restart load-balancer
    ```

> [!TIP] Run `docker compose ps` and look at the `load-balancer` row. `CREATED` shows how long ago the container was created, while `STATUS` shows how long it's been running since the restart.

3. Send a few requests to `http://localhost:8880` with `curl`, then run `docker compose logs load-balancer`. You should see JSON log lines containing `"handled request"`.

You can also try running `docker compose logs -f load-balancer`, then making `curl` requests from another terminal and watching the log entries appear live!

# Stop vs. Down

Compose gives you two ways to shut down a running project: `docker compose stop` and `docker compose down`. They sound similar, but they leave different things behind.

## `docker compose stop`

[`docker compose stop`](https://docs.docker.com/reference/cli/docker/compose/stop/) stops all running containers in the current project, **without removing them** and without touching the default network:

```sh
docker compose stop
```

This works just like `docker stop` – and it's also what happens when you hit Ctrl+C while running `docker compose up` in _non_-detached mode.

Stopped containers disappear from `docker compose ps`, but they **still show up in `docker compose ps -a`** with an `Exited` status, and you can bring them back up with `docker compose start` (or again `docker compose up`).

## `docker compose down`

[`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/) goes further: it stops **and removes** the project's containers, and deletes the auto-created default network:

```sh
docker compose down
```

Use `down` when you're done with a project or want a clean slate. The next time you run `docker compose up -d`, Compose recreates the containers and default network fresh from `compose.yaml`.

> [!INFO] Neither `stop` nor `down` removes pulled images or touches files on your host machine. Your `compose.yaml`, `Caddyfile`, and HTML files stay right where they are.

# Project Lifecycle

We've now used all the core Docker Compose lifecycle commands: `up`, `down`, `start`, `stop`. Each command affects a different subset of project resources, from images and containers to the default network and host files.

Try stepping through the commands below, in different sequences, and watch what changes. (Also note what stays put!)

A few things worth noticing as you click around:

- **`stop` pauses, `down` removes.** After `stop`, the containers and the `app_default` network still exist, so `start` (or `up`) brings back the _exact same_ containers with the same IDs (the hash values).
    
    After `down`, both the containers and the default network are _gone_. `start` then has nothing to resume; you have to run `up` again to create brand new containers with fresh IDs.
    
- **Images stay cached.** The first `up` pulls `nginx` and `redis` onto the host, and `down` leaves those cached images alone. That's why, in the real world, you'll find that subsequent `up` runs are faster.
    
- **Host files are unharmed.** Files on the host machine, like `compose.yaml` and `index.html`, are not removed by `stop` or `down`. The fact that they're bind-mounted into containers doesn't make them removable.

# Building Images

So far we've kept things simple with off-the-shelf images like Caddy and nginx. All we had to do in `compose.yaml` was list the image name for each service. Frankly, in the real world, plenty of services _are_ that simple – grab the official `caddy` image, mount a `Caddyfile`, and you're done. Compose doesn't fight you on that.

Often, however, you'll need to package your own code into an image (or customize a prebuilt one), which means writing a `Dockerfile`.

Compose handles this with the [`build` key](https://docs.docker.com/reference/compose-file/build/). In the common scenario where you have a single `Dockerfile` in the same directory as `compose.yaml`, you just point `build` at `.`:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
  cache:
    image: redis
```

When you run `docker compose up -d`, Compose builds the `api` image from the local `Dockerfile`, pulls any prebuilt images like `redis` from a registry, and starts everything together.

> [!INFO] If your `Dockerfile` lives in a subdirectory, you can pass that path directly, e.g. `build: ./api`. For even more control – say, a custom filename like `Dockerfile.dev` – `build` also accepts an [expanded block](https://docs.docker.com/reference/compose-file/build/#illustrative-example) with `context` and `dockerfile` fields.

# Environment Variables

One advantage of letting Compose build and run your images is that `compose.yaml` gives you a clean place to declare runtime [environment variables](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/):

```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
```

If you hardcode configuration in a `Dockerfile` – as we did earlier – you need to rebuild the image every time a value changes. Passing variables on the command line with `docker run -e FOO=BAR` also works (technically...), but it gets clunky _fast_.

Declaring env vars in `compose.yaml` is another "best of both worlds" setup: config is easy to track _and_ decoupled from container images. When you change a variable and rerun `docker compose up -d`, Compose recreates the container with the new config without rebuilding the image.

## Overriding `Dockerfile`

If a `Dockerfile` sets an `ENV` value and `compose.yaml` sets the same variable under `environment`, **Compose wins**. It works just like overriding a `Dockerfile`'s `ENV` default with `docker run -e`.

## Environment Files

You _definitely_ don't want secrets like API keys and database passwords in your `Dockerfile` or `compose.yaml`, since these files live in version control. Instead, you can put secrets in a gitignored `.env` file and load them into a Compose service with [`env_file`](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/#use-the-env_file-attribute):

```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
    # A gitignored file for API keys etc.
    env_file: .env
```

# Rebuilding Services

So far, we've used a couple of different commands to make Docker Compose pick up changes:

- **If we edited `compose.yaml`** (like adding an environment variable) → `docker compose up -d` detects the change and recreates the container.
- **If we edited a bind-mounted file** (like `Caddyfile`) → `docker compose restart` restarts the service so it reads the updated file.

But if we make changes to a `Dockerfile` or any application code or files that get copied into the image, Compose _will not detect that automatically_. Once the image exists in the local cache, running plain `docker compose up -d` or `docker compose restart` just reuses the old image!

To tell Compose explicitly to rebuild the image before recreating the container, add the [`--build` flag](https://docs.docker.com/reference/cli/docker/compose/up/):

```sh
docker compose up -d --build
```

> [!QUOTE] You might be tempted to add the `--build` flag all the time just to be safe. But keep in mind: that's slower; Compose will rebuild _every_ service that has a `build` key; and it will litter your system with old images until you [prune](https://docs.docker.com/reference/cli/docker/system/prune/).

## Rebuild Without Deploying

If you want Compose to rebuild images but _not_ to create containers with them yet, you can run [`docker compose build`](https://docs.docker.com/reference/cli/docker/compose/build/). The fresh images will be used the next time you run `docker compose up -d`.

This can be useful for making sure a new image builds successfully while the current container stays running.

# Named Volumes

When we set up Caddy earlier, we used **bind mounts** – mapping files that live on the host system directly into paths inside a container:

```yaml
services:
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

That was the right call for `Caddyfile` because it would be part of the project repo, saved in version control next to `compose.yaml`. Every time `load-balancer` starts, it reads the local config file.

Bind mounts aren't always the best fit, though. When a service manages _its own runtime data_ – like DB records or blog posts – it's usually better to let Docker handle the storage with a [**named volume**](https://docs.docker.com/reference/compose-file/volumes/).

## Two-Part Syntax

Configuring a named volume in `compose.yaml` takes two parts: **declaring the volume** in a top-level `volumes` section (_parallel_ to `services`), and **mounting** it inside the service that uses it.

```yaml
services:
  db:
    image: postgres
    volumes:
      - pg-data:/var/lib/postgresql/data

volumes:
  pg-data:
```

In this example, the `volumes` block declares `pg-data`. It doesn't specify anything else because we don't need extra config; we're just telling Compose to create the volume if it doesn't exist (or reuse it if it does). Then the `db` service mounts `pg-data` into Postgres's data directory.

Just like containers and the default network, Compose _prefixes_ named volumes with the project name. You'll end up with something like `myapp_pg-data`.

## Syntax Differences

Bind mounts and named volumes can look pretty similar under a service's `volumes` list. Pay close attention to the _host side_ of the mapping, to the left of the colon:

- **Bind mount:** Starts with an _explicit relative or absolute path_, for example `./Caddyfile` or `/etc/app/config`.
- **Named volume:** Uses a _bare volume name_ like `pg-data`, which matches an entry in the top-level `volumes` block.

If you put a volume name in a mapping that has no corresponding entry in the `volumes` block, `docker compose up` will immediately exit with an error.

> [!QUOTE] That's Docker doing you a favor; you wouldn't want it to create a new volume because you made a typo.
Bind mounts are actually _riskier_ that way. If the exact path on the host side doesn't exist, Docker will happily create an empty directory for you. Then you'll be wondering why your service is broken.

## Volumes Persist

Running `docker compose stop`, or even `docker compose down`, does _not_ remove named volumes. Containers are meant to be ephemeral, created and destroyed as needed. **Application data is not that way.** Once a named volume exists, recreating containers with `down` and `up` automatically reattaches the same data.

> [!WARNING] Take care before deleting a Docker-managed volume! Once it's gone, the data inside is gone for good.

# Cleanup

Docker-managed volumes are ordinarily left alone by `docker compose down` – and for good reason. When you genuinely want a thorough cleanup that removes volumes too, pass the `--volumes` flag:

```sh
docker compose down --volumes
```

The [`--volumes` flag](https://docs.docker.com/reference/cli/docker/compose/down/#options) (short form `-v`) tells Compose to delete any _named_ volumes declared in the top-level `volumes` block of the current `compose.yaml`, along with any [_anonymous_ volumes](https://docs.docker.com/engine/storage/volumes/#named-and-anonymous-volumes) attached to the project's services.

This is a more destructive command. Use it only when you're intentionally resetting a project or cleaning up data you know you don't need anymore.

> [!QUOTE] Seriously, don't get in the habit of adding `-v` as a matter of course. It'll burn you at some point.

## What `down --volumes` Leaves

Even with `--volumes`, `docker compose down` still leaves several things untouched:

- **Host files** – `compose.yaml` and any bind-mounted files on your host machine are never deleted by `docker compose down`, regardless of flags.
- **Container images** – pulled and built images stay cached locally (unless you explicitly pass `--rmi`).
- **Other projects** – `down` only ever removes resources belonging to the _current project_.

Plain `docker compose down` is meant to be low-risk. Adding `--volumes` means removing some data, but it's still scoped to one project.

## System-Level Pruning

Over time, Docker accumulates cruft across all the projects you work on. Below are the main system-level pruning commands worth knowing. _Use any of these with great care_.

- [`docker system prune`](https://docs.docker.com/reference/cli/docker/system/prune/): Removes all stopped containers, unused networks, dangling images (with a `<none>` tag) left behind by rebuilds, and dangling build cache. This leaves tagged images and all volumes.
- `docker system prune -a`: Same as the above, plus **all unused images** (even tagged ones) and all unused build cache. This still doesn't touch volumes.
- `docker system prune --volumes`: Same as default `system prune`, plus unused _anonymous_ volumes. (_Unlike `docker compose down --volumes`, this leaves named volumes alone_.)
- [`docker volume prune`](https://docs.docker.com/reference/cli/docker/volume/prune/): Removes only unused anonymous volumes.
- `docker volume prune -a`: Removes _all_ unused volumes, whether named or anonymous.

If you find this overwhelming, don't worry – it's _hella confusing_. Docker creates many kinds of resources on the host system and offers an equally wide range of cleanup commands. **When in doubt, stick to the plain forms of `docker compose down` and default `docker system prune`.**

