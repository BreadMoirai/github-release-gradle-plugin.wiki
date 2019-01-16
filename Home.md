# Configuration

## Fields
- [owner](#owner)  
- [repo](#repo)  
- [authorization](#authorization)  
- [tagName](#tagname)  
- [targetCommitish](#targetcommitish)  
- [releaseName](#releasename)  
- [body](#body)  
- [draft](#draft)  
- [prerelease](#prerelease)  
- [releaseAssets](#releaseassets)  
- [overwrite](#overwrite)  
- [allowUploadToExisting](#allowUploadToExisting)  (since 2.2.2)

[Examples](#examples)

For every field, it may be set using any of the following methods
```groovy
githubRelease {
  // standard method call
  field 'value'
  field('value')  
  setField 'value'
  setField('value')
  field = 'value'
  
  // using a closure for deferred computations
  field { getValue() }
  setField { getValue() }
}
```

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
For authorization, either a token or username and password is required.
A token can be acquired from `user settings > developer settings` on Github which must contain repo permissions.
In lieu of a token, the username and password can be used as shown below.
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

## tagName
This field specifies the name of the git tag to use or create for this release.  
By default this is set to `"v$project.version"`
```groovy
githubRelease {
  tagName 'v1.0.0'
  tagName { 'v1.0.0' }
  tagName = 'v1.0.0'
  setTagName('v1.0.0')
}
```

## targetCommitish
This field specifies the target commit hash that this release should point to.
Be default, this is set to `'master'`
```groovy
githubRelease {
  targetCommitish 'master'
  targetCommitish { 'master' }
  targetCommitish = 'master'
  setTargetCommitish('master')
}
```

## releaseName
The name of the release.  
By default, this is set to whatever the [tagName](#tagName) is set to.
```groovy
githubRelease {
  releaseName 'v1.0.0'
  releaseName { 'v1.0.0' }
  releaseName = 'v1.0.0'
  releaseName('v1.0.0')
}
```

## body
The body of the release.
By default, this is empty.
However, we provide a [changelog](#changelog) that attempts to retrieve the list of commits ranging from the most current to the release prior to this one.
```groovy
githubRelease {
  body 'Hello world!'
  body { 'Hello world!' }
  body = 'Hello world!'
  setBody('Hello world!')

  body changelog {
    ...
  }
}
```

### changelog
`executable` is set to `'git'` by default as the changelog makes a call to `git rev-list` to retrieve a list of past commits. If the `git` executable is not available in the Path, the path to the executable must be set.  
`currentCommit` identifies the most recent commit tied to this release. By default, it is set to `'Head'`.  
`lastCommit` identifies the oldest commit that should be included. By default, this will make a call to the Github API and look for the most recent release before the current one and use that release's targetCommitish.  
`options` is a list of strings that is passed to the `git rev-list` command. By default, this is set as `["--format=oneline", "--abbrev-commit", "--max-count=50"]`
```groovy
githubRelease {
  body changelog {
    executable 'git' //path to git executable
    currentCommit 'HEAD' //optional
    lastCommit 'HEAD~10' //optional
    options(["--format=oneline", "--abbrev-commit", "--max-count=50", "graph"]) //optional
  }
  
  body {
    changelog().call()
      .readLines()
      .stream()
      .map{ "- $it" }
      .collect(Collectors.joining('\n', '## Changelog\n', ''))
  }
}
```

## draft
A boolean to mark this release as a draft or not.
By default, this value is set to `false`.
```groovy
githubRelease {
  draft false
}
```

## prerelease
A boolean to mark this release as a prerelease or not.
By default, this value is set to `false`.
```groovy
githubRelease {
  prerelease false
}
```

## releaseAssets
This is a FileCollection of the files that you would like to upload with your release.
```groovy
githubRelease {
  releaseAssets.from('build/libs')

  
  FilenameFilter filter = { dir, filename -> filename.contains(project.version) }
  releaseAssets = jar.destinationDir.listFiles filter 
}
```

## overwrite
This field is used to determine if any existing releases should be overwritten or not.
```groovy
githubRelease {
  overwrite true
  <!-- 
  overwrite {
    def result = null
    new SwingBuilder().edt {
      dialog(modal: true,
        title: 'Overwrite Existing',
        alwaysOnTop: true,
        resizable: false,
        locationRelativeTo: null,
        pack: true,
        show: true
      ) {
        vbox {
          label(text: 'An existing Github release has been found. Would you like to delete it?')
          button(defaultButton: true, text: 'Yes', actionPerformed: {
            result = true
            dispose()
          })
          button(text: 'No', actionPerformed: {
            result = false
            dispose()
          })
        }
      }
    }
    return result
  }
  -->
}
```

## allowUploadToExisting
This field is mutually exclusive to [`overwrite`](#overwrite). If a release already exists, this option will only upload [`releaseAssets`](#releaseAssets) assets to that release. If [`overwrite`](#overwrite) is set to `true`, then [`overwrite`](#overwrite) takes precedence and this field is ignored. By default, this value is set to `false`.
```groovy
githubRelease {
  allowUploadToExisting true
}
```

# Examples
Minimal configuration
```groovy
githubRelease {
  token getProperty('github.token')
  FilenameFilter filter = { dir, filename -> filename.contains(project.version) }
  releaseAssets = jar.destinationDir.listFiles filter 
}
```