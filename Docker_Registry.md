## The Docker image registry
To store the Docker images used to test and deploy WA code, we're using a private registry at **docker.cmclinnovations.com**.
You can request login details by emailing support\<at\>cmclinnovations.com with the subject 'Docker registry access'.
Note that, for now, developers only have pull access; if you want to push an image, you'll need to contact one of the administrators at CMCL, either using the same email address, or by contacting them directly.

## Authentication
Connecting to a registry will cause Docker to write your credentials to disk.
Unless you have encryption software set up, they will be stored in your Docker configuration file (~/.docker/config.json) in a form that is trivially decoded.  If anybody else is likely to have access to that file you should [set up a credential store](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Docker_EncryptingCredentials) **before** connecting to the registry.

## Connecting to the registry

On the command line (in your WSL2 distro, if you're using Windows), enter
```
docker login docker.cmclinnovations.com -u <username>
```
then enter the password when prompted.
You should only need to do this once; Docker will reconnect to the registry automatically using your stored credentials when necessary (although you will need to enter the credential store password, if you're using one).
