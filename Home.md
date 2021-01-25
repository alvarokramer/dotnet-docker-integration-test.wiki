# Creating a CI/CD pipeline with Azure DevOps (working title)

## Creating a Dockerfile to application

## Creating the pipeline on Azure DevOps

### YAML vs Classic

Azure DevOps provides two forms of creating a pipeline: classic interface and YAML syntax.

YAML syntax have some advantages over classic interface that are worth mention. It is a file committed in the repository so it is versioned and can be reviewed like the rest of the code. Also, this mode has been receiving more attention from Microsoft. [Some features are not available in the classic interface](https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started/pipelines-get-started?view=azure-devops#feature-availability) like pipeline templates which provides a way of reusing content and logic.

On the other hand classic interface has the advantage of been simple to use and do not require learning a domain specific language. It's easier for the team to understand the pipeline steps and make quick changes for experimentation.

For this motive we preferred to use the classic interface in this article.

### Azure Container Registry

Azure Container Registry is a service provided by Microsoft to host Docker and OCI images in a private repository. It can be easily integrated with Azure DevOps to create CI/CD pipelines. In this article we use the Container Registry to host the generated images.

## Creating the release on Azure DevOps

### Azure App Service

### Azure Kubernetes Service

## References

https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-5.0