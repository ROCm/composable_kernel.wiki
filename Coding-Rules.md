# code review
* For a review comment, only the original reviewer can "resolve" it.
* If a PR is merged before all comments are resolved, an post-merge issue need to be created and refer to all unaddressed comments.

# coding style
* only ```index_t``` and ```long_index_t``` should be used for index calculation in GPU code, ```int``` or ```long``` is not allowed

* Naming style
   * Use camel case for all Classes, member function, Template argument. ```NameForClass```
   * Use ```void function_name()```
   * ```class_member_```
   * ```local_variable```


* Must add bracket for all ```if``` and ```else```