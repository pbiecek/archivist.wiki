<h1> Repository </h1>

<h5> Repository stores specific values of an object, different for various object's classes, and objects themselves. 

Repository is folder with an SQLite database stored in a file named backpack.db and a subdirectory named gallery with collection of object saved as .rda files. </h5>

Functions using Repository are:
- `saveToRepo`,
- `rmFromRepo`,
- `loadFromLocalRepo`,
- `loadFromGithubRepo`,
- `searchInLocalRepo`,
- `searchInGithubRepo`,
- `summaryLocalRepo`,
- `summaryGithubRepo`.

Function creating Repository is: 
- `createEmptyRepo`.