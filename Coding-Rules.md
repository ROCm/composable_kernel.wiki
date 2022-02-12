# Code Review
* For a review comment, only the original reviewer can "resolve" it.
* If a PR is merged before all comments are resolved
   * A post-merge issue need to be created to track all unaddressed comments.
   * PR author need to reuse the same PR branch to address all unaddressed comments, so all history of conversation are kept.

# Coding Style
* only ```index_t``` and ```long_index_t``` should be used for index calculation in GPU code, ```int``` or ```long``` is not allowed

* Naming style
   * Use camel case for all Classes, member function, Template argument. ```NameForClass```
   * Use ```void function_name()```
   * ```class_member_```
   * ```local_variable```


* Must add bracket for all ```if``` and ```else```