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
```groovy
githubRelease {
  token 'TOKEN'
  token { 'TOKEN' }
  token = 'TOKEN'
  setToken('TOKEN')

  authorization 'Token TOKEN'
  ...

  authorization 'Basic ' + Base64.encoder.encodeToString('username:password'.bytes)
  ...

  authorization {
    def result = null
    new SwingBuilder().edt {
      dialog(modal: true, 
          title: 'Login to Github', 
          alwaysOnTop: true, 
          resizable: false, 
          locationRelativeTo: null, 
          pack: true, 
          show: true
      ) {
        vbox {
          label(text: "username")
          def username = textField()
          label(text: "password")
          def password = passwordField()
          button(defaultButton: true, text: 'Login', actionPerformed: {
            result = 'Basic ' + Base64.encoder.encodeToString("$username.text:$password.password".bytes)
            dispose()
          })
        }
      }
    }
    return result
  }
}
```



