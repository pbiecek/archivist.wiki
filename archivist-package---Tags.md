Archivist package is a set of tools for datasets and plots archivisation in [R](http://cran.r-project.org/). 

Each artifact can be archived with his unique `Tags` which are attributes of an artifact. They can be the artifact's `name`, `class` or `archiving date`. Furthermore, for various artifact's classes more different `Tags` are available. 

A `Tag` is represented as a string and usually has the following structure `"Tagkey:Tagvalue"`, e.g., `"name:iris"`.

`Tags` are stored in the Repository. If data is extracted from an artifact then a special `Tag` named `relationWith` is created. It specifies with which artifact this data is related to.

The list of supported artifacts which are divided thematically is presented below:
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
1 b8dd49ea9a02e811fbd0ae4c143d944c                                  name:glmnet1
2 b8dd49ea9a02e811fbd0ae4c143d944c                                   class:elnet
3 b8dd49ea9a02e811fbd0ae4c143d944c                                  class:glmnet
4 b8dd49ea9a02e811fbd0ae4c143d944c                      date:2014-09-08 20:37:01
5 5b2b141d04be9ac58a5c93acd4cd26dd relationWith:b8dd49ea9a02e811fbd0ae4c143d944c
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
1 4f84d3942c6cf910fc70d0031cb4e07d                                     labelx:gp
2 4f84d3942c6cf910fc70d0031cb4e07d                                      labely:y
3 4f84d3942c6cf910fc70d0031cb4e07d                                      class:gg
4 4f84d3942c6cf910fc70d0031cb4e07d                                  class:ggplot
5 4f84d3942c6cf910fc70d0031cb4e07d                                name:myplot123
6 4f84d3942c6cf910fc70d0031cb4e07d                      date:2014-09-08 20:34:33
7 05eaf6413ffa4d961c01a49ee5852822 relationWith:4f84d3942c6cf910fc70d0031cb4e07d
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
3 db864b3dcc09888f5f7f2750b4ab553d                                   class:twins
4 db864b3dcc09888f5f7f2750b4ab553d                      date:2014-09-08 20:35:24
5 db864b3dcc09888f5f7f2750b4ab553d                          ac:0.797755535467609
6 c2380a7b8c090d6564ff12cdd60aaf7f relationWith:db864b3dcc09888f5f7f2750b4ab553d
````

<h3> partition  </h3>
<h5> which is a result of pam, clara or fanny functions </h5>
- date
- name
- class
- objective
````{Ruby}
                          artifact                                           tag
1 61e6234931cc6aec06f53b311dbbf5dc                                   name:fannyx
2 61e6234931cc6aec06f53b311dbbf5dc                                   class:fanny
3 61e6234931cc6aec06f53b311dbbf5dc                               class:partition
4 61e6234931cc6aec06f53b311dbbf5dc                      date:2014-09-08 20:35:56
5 61e6234931cc6aec06f53b311dbbf5dc                     objective:13.605885434483
6 61e6234931cc6aec06f53b311dbbf5dc                               objective:1e-15
7 b401aa1d192907a8ff7d231c87fc8336 relationWith:61e6234931cc6aec06f53b311dbbf5dc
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

<h2> Storing origin code as a `name Tag` </h2>
This is possible when using chaining code like this below:
````{Ruby}
> # origin of the artifacts stored as a name - chaining code
> library(dplyr)
> exampleRepoDir <- tempdir()
> createEmptyRepo( repoDir = exampleRepoDir )
> data("hflights", package = "hflights")
> hflights %>%
+   group_by(Year, Month, DayofMonth) %>%
+   select(Year:DayofMonth, ArrDelay, DepDelay) %>%
+   saveToRepo( exampleRepoDir, chain = TRUE ) %>%
+ # here the artifact is stored but chaining is not finished
+ summarise(
+   arr = mean(ArrDelay, na.rm = TRUE),
+   dep = mean(DepDelay, na.rm = TRUE)
+ ) %>%
+   filter(arr > 30 | dep > 30) %>%
+   saveToRepo( exampleRepoDir ) 
[1] "9013563d1069359f9b7d7a49c49b0a1f"
>   # chaining code is finished and after last operation the
>   # artifact is stored
>   showLocalRepo( exampleRepoDir, "tags" )[,-c(1,3)]
 [1] "name:hflights %>% group_by(Year, Month, DayofMonth) %>% select(Year:DayofMonth,     ArrDelay, DepDelay)"                                                                                                                                                                               
 [2] "varname:Year"                                                                                                                                                                                                                                                                          
 [3] "varname:Month"                                                                                                                                                                                                                                                                         
 [4] "varname:DayofMonth"                                                                                                                                                                                                                                                                    
 [5] "varname:ArrDelay"                                                                                                                                                                                                                                                                      
 [6] "varname:DepDelay"                                                                                                                                                                                                                                                                      
 [7] "class:grouped_df"                                                                                                                                                                                                                                                                      
 [8] "class:tbl_df"                                                                                                                                                                                                                                                                          
 [9] "class:tbl"                                                                                                                                                                                                                                                                             
[10] "class:data.frame"                                                                                                                                                                                                                                                                      
[11] "date:2014-09-08 20:42:20"                                                                                                                                                                                                                                                              
[12] "name:hflights %>% group_by(Year, Month, DayofMonth) %>% select(Year:DayofMonth,     ArrDelay, DepDelay) %>% saveToRepo(exampleRepoDir, chain = TRUE) %>%     summarise(arr = mean(ArrDelay, na.rm = TRUE), dep = mean(DepDelay,         na.rm = TRUE)) %>% filter(arr > 30 | dep > 30)"
[13] "varname:Year"                                                                                                                                                                                                                                                                          
[14] "varname:Month"                                                                                                                                                                                                                                                                         
[15] "varname:DayofMonth"                                                                                                                                                                                                                                                                    
[16] "varname:arr"                                                                                                                                                                                                                                                                           
[17] "varname:dep"                                                                                                                                                                                                                                                                           
[18] "class:grouped_df"                                                                                                                                                                                                                                                                      
[19] "class:tbl_df"                                                                                                                                                                                                                                                                          
[20] "class:tbl"                                                                                                                                                                                                                                                                             
[21] "class:data.frame"                                                                                                                                                                                                                                                                      
[22] "date:2014-09-08 20:42:20"   
````
Functions using `Tags` are:
- `addTagsRepo`,
- `getTagsLocal`,
- `getTagsGithub`,
- `searchInLocalRepo`,
- `searchInGithubRepo`.

<h5> Note </h5>
In the following way one can specify his own `Tags` for artifacts by setting artifact's attribute before call of the `saveToRepo` function:
`attr(x, "tags" ) = c( "name1", "name2" )`, where `x` is artifact and `name1, name2` are Tags specified by a user. It can be also done in a new, simpler way by using \code{userTags} parameter like this: 
`saveToRepo(model, repoDir, userTags = c("my_model", "do not delete"))`.
