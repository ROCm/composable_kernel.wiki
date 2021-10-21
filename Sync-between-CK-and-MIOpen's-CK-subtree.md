## ```CK``` Protected Branches
### ```CK::master``` 
* ```CK::master``` contains stable changes
* ```CK::master``` can only be updated by opening a PR from ```CK::develop```
* Don't squash commit history when merging PR from ```CK::develop``` into ```CK::master```


### ```CK::develop``` 
* ```CK::develop``` contains latest changes
* All ```CK::yyy_feature``` PRs should go into ```CK::develop```
  * It's OK to squash commit history when merging PR ```CK::yyy_feature``` into ```CK::develop```
* All ```CK::miopen_downstream-xxx_feature``` PRs should go into ```CK::develop```
  * Don't squash commit history when merging ```CK::miopen_downstream-xxx_feature``` PR into ```CK::develop```


## ```MIOpen``` Protected Branch for MIOpen-CK Sync
### ```MIOpen::CK_upstream```
* ```MIOpen::CK_upstream``` contains the latest commits from ```CK::master``` and ```MIOpen::develop```. So when you upstream a ```CK``` feature into ```MIOpen```, your branch should merge ```MIOpen::CK_upstream```


## Sync ```CK``` and ```MIOpen```
1. Update ```CK::master```
   * Merge CK PRs into ```CK::develop``` (OK to squash)
   * Create PR from ```CK::develop``` into ```CK::master```, and merge (No squash, to keep commit history)
2. Update ```MIOpen::CK_upstream```
   * Create PR from ```MIOpen::develop``` into ```MIOpen::CK_upstream```, and merge (No squash, to keep commit history)
3. Upstream: from ```CK::master``` tp ```MIOpen::CK_upstream```
   * Branch off ```MIOpen::CK_upstream``` a new branch, e.g. ```MIOpen::CK_upstream_20210101```
   * subtree pull ```CK::master``` into ```MIOpen::CK_upstream_20211021```
     * ```git subtree pull --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git master --squash```
   * Create PR from ```MIOpen::CK_upstream_20211021``` into ```MIOpen::CK_upstream``` and merge (No squash, to keep commit history)
4. Downstream: from ```MIOpen::CK_upstream``` into ```CK::develop```
   * Merge ```MIOpen::develop``` into ```MIOpen::CK_upstream```
   * ```git subtree push --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git miopen_downstream_xxx_feature```


## Development process
### Option 1 (preferred): Develop in ```CK``` first, then upstream to ```MIOpen```
* Branch off ```CK::develop```
### Option 2: Develop in ```MIOpen``` first, then downstream to ```CK```
* Branch off ```MIOpen::develop``` and merge ```MIOpen::CK_upstream```


[
![ck_and_miopen_branch drawio](https://user-images.githubusercontent.com/22615726/138200791-f5dc8da8-a214-4442-8d21-95d15133b194.png)
](url)