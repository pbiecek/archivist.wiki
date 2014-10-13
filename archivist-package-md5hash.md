<h1> md5hash </h1>

`Repository` stores specific values of an object, different for various object's classes, and objects themselves. Objects are archived with a special attribute named `md5hash`.

For every object, `md5hash` is a unique string of length 32 that comes out as a result of `digest{digest}` function, which uses a cryptographical MD5 hash algorithm. The `md5hash` of every object, that is archived to the `Repository`, is also saved to the Repository with this object's `Tags` - see [Tags](https://github.com/pbiecek/archivist/wiki/archivist-package---Tags). It enables to distinguish objects in `Repository` and facilitates searching and loading them.

Functions that take `md5hash` as a parameter are:
- `rmFromRepo`,
- `loadFromLocalRepo`,
- `loadFromGithubRepo`,
- `copyLocalRepo`,
- `copyGithubRepo`,
- `getTagsGithub`,
- `getTagsLocal`.

Functions returning `md5hash` as a value are:
- `searchInLocalRepo`,
- `searchInGithubRepo`,
- `multiSearchInLocalRepo`,
- `multiSearchInGithubRepo`,
- `shinySearchInLocalRepo`,
- `saveToRepo`.

Functions returning `md5hahes` as a data.frame are:
- `showLocalRepo`,
- `showGithubRepo`.