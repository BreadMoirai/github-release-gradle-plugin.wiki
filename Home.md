# Configuration

## Fields
[owner](#owner)
[repo](#repo)
[authorization]
[tagName]
[targetCommitish]
[releaseName]
[body]
[draft]
[prerelease]
[releaseAssets]
[overwrite]

## owner
This field specifies the user or organization that the github repo belongs to.  
By default, if this property is not set, it is inferred using the last part of the project.group value.
If 
```groovy
group = com.github.breadmoirai
``` 
then
```groovy
githubRelease {
  owner = 'breadmoirai'
}
```


