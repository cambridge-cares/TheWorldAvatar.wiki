# The CARES image registry

Docker images used in The World Avatar project should be pushed to, and pulled, from the Cambridge CARES GitHub Docker image registry at `ghcr.io/cambridge-cares/`. Instructions for how to do this can be found [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic).

## Authentication

Connecting to a registry will write your credentials to disk. If you have a credential store set up, the password will be stored there (Docker Desktop on Windows should handle this by default, for example). If you don't, we recommend you follow [these instructions](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Docker%3A-Encrypting-credentials) to install one **before** connecting to the registry, otherwise the password will be stored in your configuration file (~/.docker/config.json) in a form that is trivially decoded.

## Connecting to the registry
On the command line (in your WSL2 distro, if you're using Windows), enter the below.

```
docker login ghcr.io/cambridge-cares/ -u <username>
```

Then provide your GitHub access token when prompted. You should only need to do this once; Docker will reconnect to the registry automatically using your stored credentials when necessary (although in some cases you may need to re-enter the credential store password).

## Pulling images
To test that you're able to pull an image successfully, try running the following command.

```
docker pull ghcr.io/cambridge-cares/blazegraph_for_tests:1.0.0
```

# The CMCL image registry

Some of the older images, are stored on a private registry at `docker.cmclinnovations.com`. These images should no longer be used within codebases committed to The World Avatar repository. If you are sure that you require access to one, please contact the CMCL team to get the image migrated to the GitHub image registry.

