## Preamble
Note that for these support tasks elevated permissions are required.
This document is not a replacement for the [jfrog page](https://www.jfrog.com/confluence/display/JFROG/Get+Started) where further and more detailed information can be found. This is just a list of issues and tasks we have encountered during our life with JFROG's Artifactory and XRAY meant to hopefully speed you along without needing to go through more documentation than necessary.


## Adding a new remote repository

Sometimes a user will want a repository added so that they can download packages not available in our current channels.
A [remote repository](https://www.jfrog.com/confluence/display/JFROG/Repository+Management#RepositoryManagement-RemoteRepositories) serves as a caching proxy for a repository managed at a remote URL. 

To add a remote repository; Navigate to the `Administration Tab` followed by `Repositories`, hit `Add Repositories`, and then finally click `Remote Repository`
![image](https://user-images.githubusercontent.com/23174198/215499114-071d56bf-4279-4c5a-88cf-ad7af7db3e37.png)

From there click the package type you want added then fill in the fields. In my experience most of them were unnecessary, but you can view the additional fields and descriptions [here](https://www.jfrog.com/confluence/display/JFROG/Remote+Repositories)


## Setting Permissions on the remote repository
### Using a pre-existing permissions
You will need to navigate to `Identity and Access` followed by `Permissions`. In there you can edit the `Any Remote` permission. This permission is for remote repositories that are generally available to the AAW and other projects that leverage our Artifactory instance. 
Just hit the "pen" icon to `Edit Repositories` and drag the `Available Repository` to the `Included Repositories`
![image](https://user-images.githubusercontent.com/23174198/215515686-911a9852-77ef-43fe-827e-f1c3f586de88.png)



### Creating a new permission
Hit the `New Permission` Option, name the permission and add a repository you want the permission to apply to. Hit the `Users` tab to then add any specific users, as well as specific permissions on the repository selected earlier. 
The catch here is that since it is a `Remote Repository` you will need to add the `Deploy/Cache` option in addition to the `Read` option as if you only selected `Read`, the user will only be able to see and use what is in the cache, as without the `Deploy/Cache` option the user cannot make a request to Artifactory to pull a new package from the remote repository.


## Resolving and using the remote repository.

Normally you can just use the `Set Me Up` feature and it will direct you on how to use it
![image](https://user-images.githubusercontent.com/23174198/215561753-3a328822-72a9-473a-857c-d05a0687c71c.png)

**Note**: For use inside the AAW production cluster, the URL will not be the same as what is shown in the `Set Me Up`. You will need to refer to the internal service url of `http://jfrog-platform-artifactory-ha.jfrog-system:8081/`
We already have conda-forge, pypi, and cran pre-configured to be used in our images as well.

### Kubeflow-container dockerfile configuration
Depending on the type of repository added, you may want to add some default configuration to our dockerfiles so users can use packages without needing to paste in the full service url. Take for example adding a conda repository, you would want something similar to [this](https://github.com/StatCan/aaw-kubeflow-containers/blob/ef9b29f311476a555cd18b8b2d1b5d83acca6101/docker-bits/%E2%88%9E_CMD.Dockerfile#L19). That would allow users to install with `conda` [without the long url](https://github.com/StatCan/daaas/issues/1405#issuecomment-1339414375). As of right now this also has to be done for [remote-desktop here](https://github.com/StatCan/aaw-kubeflow-containers/blob/a1356fed483ee470502aaa1c24cd097da117e99a/resources/remote-desktop/.condarc#L2)

## Common support tasks

### User cannot download pypi package
Oftentimes this means that XRAY is down, and due to the blocking policy on the pypi repository, unscanned artifacts get blocked. The other time may be due to https://github.com/StatCan/daaas/issues/1520. Where the database seemingly gets stuck in the "sync" and as noted "Indexing may not be available during database sync" which is important for XRAY to do its work. 

### XRAY being down
This could be for a multitude of reasons and some of them can be solved with a simple restart of the statefulset (or forcibly killing the pod and letting it come back online).
#### XRAY Storage is full
Another reason for this is the XRAY [data folder getting too full](https://github.com/StatCan/daaas/issues/1140) causing the Indexer to stop indexing.
In the past we have increased the size of the disk itself (like in that issue above), but we've also just gone and deleted some of the files. For example in [this issue](https://github.com/StatCan/daaas/issues/978#issuecomment-1227391661) we went through some of the older big files and deleted them. After doing this manual cleanup everything (including the database sync) seemed to be working fine.
As we do not want to have to do that everytime, we have an issue open to [upgrade jfrog](https://github.com/StatCan/daaas/issues/1328) which would allow us to make use of [setting a retention period](https://github.com/StatCan/daaas/issues/978#issuecomment-1220593382) for this data


### Artifactory being down
Like with XRAY, a quick possible solution is to restart the statefulset (or forcibly killing the pod and letting it come back online). Having said that, we have had an [actual issue with the underlying database](https://github.com/StatCan/daaas-private/issues/45) before. The solution there was to give the database a gentle push and everything eventually came back online.


