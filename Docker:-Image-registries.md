# The Cambridge CARES GitHub Docker image registry
Most TWA Docker images, for agents, etc., should be pushed to and pulled from the Cambridge CARES GitHub Docker image registry `ghcr.io/cambridge-cares/`.
Instructions for how to do this can be found [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic).

Some utility docker images can be found at:
- [`ghcr.io/cambridge-cares/blazegraph:1.1.0`](https://github.com/orgs/cambridge-cares/packages/container/package/blazegraph)
- [`ghcr.io/cambridge-cares/fileserver:1.1.0`](https://github.com/orgs/cambridge-cares/packages/container/package/fileserver)

# The CMCL Docker image registry
Some of the older agent images, but also the stack-manager and stack-data-uploader images, are stored on a private registry at `docker.cmclinnovations.com`.
You can request login details by emailing support\<at\>cmclinnovations.com with the subject 'Docker registry access'.
Note that, for now, developers only have pull access; if you want to push an image, you'll need to contact one of the administrators at CMCL, either using the same email address, or by contacting them directly.

## Authentication
Connecting to a registry will write your credentials to disk.
If you have a credential store set up, the password will be stored there (Docker Desktop on Windows should handle this by default, for example).
If you don't, we recommend you follow [these instructions](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Docker%3A-Encrypting-credentials) to install one **before** connecting to the registry, otherwise the password will be stored in your configuration file (~/.docker/config.json) in a form that is trivially decoded.

## Connecting to the registry
On the command line (in your WSL2 distro, if you're using Windows), enter
```
docker login docker.cmclinnovations.com -u <username>
```
then provide the password when prompted.
You should only need to do this once; Docker will reconnect to the registry automatically using your stored credentials when necessary (although in some cases you may need to re-enter the credential store password).

## Pulling images
To test that you're able to pull an image successfully, try
```
docker pull docker.cmclinnovations.com/gas-grid-vis-dev:1.0.0-SNAPSHOT
```


