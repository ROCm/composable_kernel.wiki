## Protected Branches for syncing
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

### ```MIOpen::CK_upstream```
* ```MIOpen::CK_upstream``` contains the latest commits from ```CK::master``` and ```MIOpen::develop```. So when you upstream a ```CK``` feature into ```MIOpen```, your branch should merge ```MIOpen::CK_upstream```


## Preparation for syncing
### Update ```CK::master```
* Merge CK PRs into ```CK::develop``` (OK to squash)
* Create PR from ```CK::develop``` into ```CK::master```, and merge (No squash, to keep commit history)

### Update ```MIOpen::CK_upstream```
* Merge MIOpen PRs into ```MIOpen::develop``` (OK to squash)
* Create PR from ```MIOpen::develop``` into ```MIOpen::CK_upstream```, and merge (No squash, to keep commit history)

## Sync Upstream: from ```CK::master``` to ```MIOpen::CK_upstream```
* Create a new branch (e.g. ```MIOpen::CK_upstream_20210101```) from ```MIOpen::CK_upstream```
* git subtree pull ```MIOpen::CK_upstream_20211021``` from ```CK::master```
  * ```git subtree pull --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git master --squash```
* Create PR from ```MIOpen::CK_upstream_20211021``` into ```MIOpen::CK_upstream```, and merge (No squash, to keep commit history)

## Sync Downstream: from ```MIOpen::CK_upstream``` into ```CK::develop```
* Merge ```MIOpen::develop``` into ```MIOpen::CK_upstream```
* git subtree push ```MIOpen::CK_upstream``` into a CK branch (e.g. ```CK::miopen_downstream_xxx_feature```
  * ```git subtree push --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git miopen_downstream_xxx_feature```
* Create PR from ```CK::miopen_downstream_xxx_feature``` into ```CK::develop```, and merge (No squash, to keep commit history)


## Development process
### Option 1 (preferred): Develop in ```CK``` first, then upstream to ```MIOpen```
* Branch off ```CK::develop```
### Option 2: Develop in ```MIOpen``` first, then downstream to ```CK```
* Branch off ```MIOpen::develop``` and merge ```MIOpen::CK_upstream```


[
![ck_and_miopen_branch drawio](https://user-images.githubusercontent.com/22615726/138200791-f5dc8da8-a214-4442-8d21-95d15133b194.png)
](url)