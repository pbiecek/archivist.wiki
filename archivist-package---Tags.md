Archivist package is a set of tools for datasets and plots archivisation in [R](http://cran.r-project.org/). 
Every object can be archived with his unique `Tags`, that depends on object's class. `Tags` are attributes of an object, i.e., a `class`, a `name`, names of object's parts, etc..  So far supported objects list is presented below. Objects are divided thematically. The list of object `Tags` vary across object's classes.

`Tags` are stored in the Repository. If data is extracted from object a special `Tag` named `relationWith` is created, and specifies with which object this data is related to.

<h5> Note </h5>
One can specify his own Tags for artifacts by setting artifact's attribute before call of the saveToRepo function like this: `attr(x, "tags" ) = c( "name1", "name2" )`, where `x` is artifact and `name1, name2` are Tags specified by an user.

Functions using `Tags` are:
- `searchInLocalRepo`,
- `searchInGithubRepo`.

Their result are [md5hashes](https://github.com/pbiecek/archivist/wiki/archivist-package-md5hash).

<h1> Regression Models </h1> 
<h3> lm </h3>
- coefname
- class
- call
- name
- date

<h3> glmnet  </h3>
- date
- name
- class
- call


<h3> survfit </h3>
- date
- name
- class
- call
- strata
- type

<h1> Plots </h1>
<h3> ggplot </h3>
- name
- class
- date
- labelx
- labely

<h3> trellis </h3>
- date
- name
- class
- call

<h1> Results of Agglomeration Methods </h1>
<h3> twins  </h3>
<h5> which is a result of agnes, diana or mona functions </h5>
- date
- name
- class
- ac


<h3> partition  </h3>
<h5> which is a result of pam, clara or fanny functions </h5>
- date
- name
- class
- call
- objective

<h3> lda </h3>
- date
- name
- class
- call

<h3> qda </h3>
- date
- name
- class
- call
- terms

<h1> Statistical tests </h1>
<h3> htest </h3>
- alternative
- method
- date
- name
- class

<h1> When non of above is specified, tags are corresponded by default </h1>
<h3> default  </h3>
- name
- class
- date

<h3> data.frame </h3>
- name
- class
- date
- varname


