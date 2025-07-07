
This guide shows how to release Assimbly.

## 1. Creating a new release

On the Gateway repo, go to (GitHub) Actions and run:

_Update version for all repositories_

Set the milestone to new snapshot version, for example:

```
5.0.0-SNAPSHOT 
```

Note: Default branch is develop

## 2. Development

Develop like normally

## 3. Finalize the version

On the Gateway repo, go to (GitHub) Actions and run:

_Update version for all repositories_

Set the milestone for version, for example:

```
5.0.0
```

## 4. Merge

Merge every repository into main.

## 5. Release

On the Gateway repo, go to (GitHub) Actions and run:

_Release for all repositories_

Use 'main' as the branch. This will create the jar files and docker images
