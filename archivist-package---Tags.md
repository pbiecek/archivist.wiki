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
- name
- date
````{Ruby}
                          artifact                                           tag
1 cd6557c6163a6f9800f308f343e75e72                                    name:model
2 cd6557c6163a6f9800f308f343e75e72                                      class:lm
3 cd6557c6163a6f9800f308f343e75e72                          coefname:(Intercept)
4 cd6557c6163a6f9800f308f343e75e72                          coefname:Sepal.Width
5 cd6557c6163a6f9800f308f343e75e72                         coefname:Petal.Length
6 cd6557c6163a6f9800f308f343e75e72                          coefname:Petal.Width
7 cd6557c6163a6f9800f308f343e75e72                      date:2014-08-28 14:24:31
8 7a761a2ae54f3d90060a9f6ca04b3506 relationWith:cd6557c6163a6f9800f308f343e75e72
````

<h3> glmnet  </h3>
- date
- name
- class
````{Ruby}
                          artifact                                           tag
1 d0c8af6c1404d3aa62b3dc3b87f50705                                  name:glmnet1
2 d0c8af6c1404d3aa62b3dc3b87f50705                                   class:elnet
3 d0c8af6c1404d3aa62b3dc3b87f50705                      date:2014-08-29 10:51:03
4 879d47c6db01bed031b881cc27876ac1 relationWith:d0c8af6c1404d3aa62b3dc3b87f50705
````


<h3> survfit </h3>
- date
- name
- class
- strata
- type
````{Ruby}
                          artifact                                           tag
1 1d85e04b24e5129f0b7577b270d24ab4                                    name:myFit
2 1d85e04b24e5129f0b7577b270d24ab4                                 class:survfit
3 1d85e04b24e5129f0b7577b270d24ab4                      date:2014-08-29 11:23:30
4 1d85e04b24e5129f0b7577b270d24ab4                                      strata:3
5 1d85e04b24e5129f0b7577b270d24ab4                                      strata:2
6 1d85e04b24e5129f0b7577b270d24ab4                                    type:right
7 917b56fd9edd81e088f8f7ada48cda95 relationWith:1d85e04b24e5129f0b7577b270d24ab4
````

<h1> Plots </h1>
<h3> ggplot </h3>
- name
- class
- date
- labelx
- labely
````{Ruby}
                          artifact                                           tag
1 f37e0377acd63db9945376a45d7c8ead                                     labelx:gp
2 f37e0377acd63db9945376a45d7c8ead                                      labely:y
3 f37e0377acd63db9945376a45d7c8ead                                  class:ggplot
4 f37e0377acd63db9945376a45d7c8ead                                name:myplot123
5 f37e0377acd63db9945376a45d7c8ead                      date:2014-08-28 14:23:36
6 7ba6aa7f818187befb3efdc8728a00ac relationWith:f37e0377acd63db9945376a45d7c8ead
````

<h3> trellis </h3>
- date
- name
- class
````{Ruby}
                          artifact                                           tag
1 506effb5781140c71a388022d3c8b004                             name:trellis.plot
2 506effb5781140c71a388022d3c8b004                                 class:trellis
3 506effb5781140c71a388022d3c8b004                      date:2014-08-29 11:01:25
4 f49104cd336e6417f89141855c0fe4a7 relationWith:506effb5781140c71a388022d3c8b004
````

<h1> Results of Agglomeration Methods </h1>
<h3> twins  </h3>
<h5> which is a result of agnes, diana or mona functions </h5>
- date
- name
- class
- ac
````{Ruby}
                          artifact                                           tag
1 db864b3dcc09888f5f7f2750b4ab553d                                     name:agn1
2 db864b3dcc09888f5f7f2750b4ab553d                                   class:agnes
3 db864b3dcc09888f5f7f2750b4ab553d                      date:2014-08-28 14:26:18
4 db864b3dcc09888f5f7f2750b4ab553d                          ac:0.797755535467609
5 c2380a7b8c090d6564ff12cdd60aaf7f relationWith:db864b3dcc09888f5f7f2750b4ab553d
````

<h3> partition  </h3>
<h5> which is a result of pam, clara or fanny functions </h5>
- date
- name
- class
- objective
````{Ruby}
                          artifact                                           tag
1 6f7ee052d93c92d59bf2e37600954f66                                   name:fannyx
2 6f7ee052d93c92d59bf2e37600954f66                                   class:fanny
3 6f7ee052d93c92d59bf2e37600954f66                      date:2014-08-28 14:27:14
4 6f7ee052d93c92d59bf2e37600954f66                    objective:13.0959721023012
5 6f7ee052d93c92d59bf2e37600954f66                               objective:1e-15
6 0d14008047b3f36d1d9c578bd3d8404a relationWith:6f7ee052d93c92d59bf2e37600954f66
````

<h3> lda </h3>
- date
- name
- class
````{Ruby}
                          artifact                                           tag
1 2ae5f73c0b979532555fb3800458a4d4                                     name:lda1
2 2ae5f73c0b979532555fb3800458a4d4                                     class:lda
3 2ae5f73c0b979532555fb3800458a4d4                      date:2014-08-28 14:27:54
4 53a9f3aa4235e111524dda17aad2ee3a relationWith:2ae5f73c0b979532555fb3800458a4d4
````
<h3> qda </h3>
- date
- name
- class
- terms
````{Ruby}
                          artifact                                           tag
1 fdf1922d88bb7369896886dfa7da16f6                                     name:qda1
2 fdf1922d88bb7369896886dfa7da16f6                                     class:qda
3 fdf1922d88bb7369896886dfa7da16f6                      date:2014-08-28 14:28:55
4 fdf1922d88bb7369896886dfa7da16f6                                        terms:
5 4d504b6c315c9be389f2e84186fa64c5 relationWith:fdf1922d88bb7369896886dfa7da16f6
````

<h1> Statistical tests </h1>
<h3> htest </h3>
- alternative
- method
- date
- name
- class
````{Ruby}
                          artifact                              tag
1 df598bf17a3f149e004eede9c68313fa                   name:this.test
2 df598bf17a3f149e004eede9c68313fa                      class:htest
3 df598bf17a3f149e004eede9c68313fa              alternative:greater
4 df598bf17a3f149e004eede9c68313fa method:Wilcoxon signed rank test
5 df598bf17a3f149e004eede9c68313fa         date:2014-08-29 11:03:45
````

<h1> When non of above is specified, tags are corresponded by default </h1>
<h3> default  </h3>
- name
- class
- date
````{Ruby}
                          artifact                      tag
1 e74a7838ca62b5998d6753a8458ef7b7           name:survModel
2 e74a7838ca62b5998d6753a8458ef7b7              class:coxph
3 e74a7838ca62b5998d6753a8458ef7b7 date:2014-08-29 11:13:11
````

<h3> data.frame </h3>
- name
- class
- date
- varname
````{Ruby}
                          artifact                      tag
1 ff575c261c949d073b2895b05d1097c3                name:iris
2 ff575c261c949d073b2895b05d1097c3     varname:Sepal.Length
3 ff575c261c949d073b2895b05d1097c3      varname:Sepal.Width
4 ff575c261c949d073b2895b05d1097c3     varname:Petal.Length
5 ff575c261c949d073b2895b05d1097c3      varname:Petal.Width
6 ff575c261c949d073b2895b05d1097c3          varname:Species
7 ff575c261c949d073b2895b05d1097c3         class:data.frame
8 ff575c261c949d073b2895b05d1097c3 date:2014-08-28 14:22:42
````