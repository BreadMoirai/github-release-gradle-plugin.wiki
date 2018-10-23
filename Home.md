# Configuration

## Fields
[owner](#owner)  
[repo](#repo)  
[authorization](#authorization)  
[tagName](#tagName)  
[targetCommitish](#targetCommitish)
[releaseName](#releaseName)  
[body](#body)  
[draft](#draft)  
[prerelease](#prerelease)  
[releaseAssets](#releaseAssets)  
[overwrite](#overwrite)  

## owner
```groovy
githubRelease {
  owner 'breadmoirai'
  owner { 'breadmoirai' }
  owner = 'breadmoirai'
  setOwner('breadmoirai')
}
```
This field specifies the user or organization that the github repo belongs to.  
By default, if this property is not set, it is inferred using the last part of the project.group value.
If 
```groovy
group = 'com.github.breadmoirai'
``` 
then
```groovy
githubRelease {
  owner = 'breadmoirai'
}
```

## repo
```groovy
githubRelease {
  repo 'github-release-gradle-plugin'
  repo { 'github-release-gradle-plugin' }
  repo = 'github-release-gradle-plugin'
  setRepo('github-release-gradle-plugin')
}
```
This field specifies the name of the github repo. 
If this field is not set, it attempts to use the `project.name` or the `rootProject.name`
```groovy
name = 'github-release-gradle-plugin'
``` 
then
```groovy
githubRelease {
  repo = 'github-release-gradle-plugin'
}
```

## authorization



