# The stack framework
**Stacks** are collections of Docker containers which can be configured and run together.
In principle, all WA services could be deployed in a single stack, but in practice we allocate services to a stack according to their [service type](../Docker:-Service-types), in order to manage resources better and secure data when deploying on the CMCL servers.

Our approach uses [docker-compose](https://docs.docker.com/compose) to manage the build-time properties of images and run-time properties of containers in each stack.
The configuration files (docker-compose.*.yml) can be be found in [Deploy/stacks](../../tree/develop/Deploy/stacks), along with some shell script wrappers that are designed to simplify some common tasks.

# When to use the stacks

Our framework has been written with both server deployment and local deployment (on individual laptops and desktops) in mind.

Scenarios in which it makes sense for developers to run stacks locally include:
* During development
  * if a new service needs to access an existing triplestore or agent, but the version deployed at kg.cmclinnovations.com doesn't yet include all of the necessary data/functionality.
  * if multiple existing services need to be updated at the same time, and have to interact with one another.
* Just before deployment
  * when a new service is ready to be deployed in a stack and the configuration is being tested locally before changes are pushed to the git repository. (This often involves extra configuration, like directing traffic to the service through our reverse proxy; please contact system administrators at CMCL before attempting this)

# Using the wrapper scripts
The shell scripts in [Deploy/stacks](../../tree/develop/Deploy/stacks) wrap around docker-compose commands to 
1. **build** some or all of the images in a stack locally (build-stack.sh),
2. **start** some or all of the containers in a stack (start-stack.sh),
3. **stop** all of the containers in a stack that's currently running (stop-stack.sh)

In the instructions below, **stack_name** can be ['agent', 'db' or 'web'](../../tree/develop/Deploy/stacks) and **mode** can be 'dev' or 'prod'. The latter allows, for example, additional services to be added to the stack on the production server, or for images to include debugging tools on the development server.

## Building images
If you make changes to the source files or Dockerfile of an image in one of the stacks, that image can be rebuilt using build-stack.sh.
**If you want to start a stack without making changes, this step isn't required - see the next section for instructions**.
Note that images in the stacks should *always* be built using this wrapper, rather than by running 'docker build ...' or 'docker-compose build ...' separately, as it automatically sets various environment variables and image properties.

To (re)build images, navigate to **Deploy/stacks** and run
```sh
./build-stack.sh [stack_name] [mode] <service_list> <--push>
```

Optional arguments and flags:
```
<service_list> : A comma-separated list of the service names (not image tags) that you want to build.
                 If this isn't supplied, all images in the stack are built.
      <--push> : An admin-only option for now, which uploads the new image to our Docker registry.
```

Example: To build the website and reverse proxy images in 'dev' mode, run:
```sh
./build-stack.sh web dev website,reverse_proxy
```

Points to note:
* If you're updating an existing image, ensure the correct version is set - see the 'image' node in Deploy/stacks/[stack_name]/docker-compose.build.yml
* Some services have separate development and production mode images; options are set in docker-compose.build.dev.yml and docker-compose.build.prod.yml and the images are distinguished by including '${MODE}' (dev or prod) in the image tag.
* Please consult CMCL admins before changing any other properties in docker-compose.build*.yml.

## Starting a stack

To spin-up one of the stacks, navigate to **Deploy/stacks** and run 
```sh
./start-stack.sh [stack_name] [mode] <--force-pull service_list> <--test> <additional_args>
```

Optional arguments and flags:
```
     --force-pull : Pull one or more images from the registry, overwriting them if they exist locally.
                    Used when (e.g.) you need to use an image snapshot that has been updated on the registry
           --test : An admin-only option that shouldn't be required in general use - contact CMCL admins for more details.
<additional_args> : Arguments to pass to 'docker-compose up' when starting the stack.
                  : One use for this is to pass a space-separated list of service names, such that only those services are started and the rest of the stack is ignored.
```

Example: To start the whole agent stack in 'prod' mode, run
```sh
./start-stack.sh agent prod
```

Points to note:
* start-stack.sh pulls images from the [registry](../Docker%3A-Image-registry) if they don't exist locally.
* The 'prod' version of the 'web' stack can only be started on CMCL's servers and won't work locally, since it depends on an SSL certificate registered to kg.cmclinnovations.com.


## Stopping a stack
To stop a running stack, navigate to **Deploy/stacks** and run 
```sh
./stop-stack.sh [stack_name] [mode] <--test>
```

Optional arguments and flags:
```
  --test : An admin-only option that shouldn't be required in general use - contact CMCL admins for more details.
```

Example: To stop the web stack when it's running in 'dev' mode:
```sh
  ./stop-stack.sh web dev
```

# Examples

## Connecting to a local triplestore

### Scenario
You're developing an agent that needs access to knowledge graph data, but you'd like to experiment with different data on your own machine before adding it to one of the triplestores at kg.cmclinnovations.com.

### Solution
Start a triplestore in the 'db' stack, upload some data to it, then connect your agent to the db stack.

### Instructions
1. **Start an instance of the db stack**, spinning up a container only for the 'blazegraph-geo' service:
```
./start-stack.sh db dev blazegraph-geo
```
2. **Add data to the triplestore** (using the browser interface at http://localhost:58083/blazegraph, for example).

3. **Spin-up your agent and connect it to the same Docker network as the db stack**.  This can be achieved by creating a docker-compose.yml file for your agent and adding the db stack's network ('db-dev') as 'external':
```Dockerfile
version: "3.8"

services:
  my_agent:
    image: my_agent:1.0.0-SNAPSHOT
    container_name: my_agent
    # Have the container join both the default network and the db_stack network, so that it can access blazegraph directly
    networks:
      - default
      - db_stack
    restart: unless-stopped

# Set up a default network for this stack and declare 'db-dev' as an external network.
# For this to work, you need to have already started the db stack in dev mode with './start-stack.sh db dev ...'
networks:
  default:
    name: my_nw
  db_stack:
    name: db-dev
    external: true
```
Then run 'docker-compose up' in the same directory as the '.yml' file, or right click on the file in VS Code and choose 'Compose Up'.

4. **Connect to the 'blazegraph-geo' container from your agent container**.  The blazegraph container is accessible via its service name and **the port that it exposes (8080)**, rather than the port mapped on the host (58083), i.e **blazegraph-geo:8080**.

The exact connection method will depend on what agent needs to do, but you can check that the connection is open by starting a shell inside your agent container with:
```
docker exec -it my_agent bash
```
or by right-clicking on the Docker container in VS Code and choosing "Attach Shell". The command below retrieves blazegraph namespaces properties in an RDF file, using curl:
```sh
curl http://blazegraph-geo:8080/blazegraph/namespace
```

Note that this example is easily adapted to connect to other stacks running locally; simply call **start-stack.sh [stack_name] [mode]**, then change the external network name from **db-dev** to **[stack_name]-[mode]**.
