# Protected Branches for syncing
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

# How to Sync
## Preparation
### Update ```MIOpen::CK_upstream```
* Merge MIOpen PRs into ```MIOpen::develop``` (OK to squash)
* Create PR from ```MIOpen::develop``` into ```MIOpen::CK_upstream```, and merge (No squash, to keep commit history)
* **At this point, need to change sure ```MIOpen::develop``` and ```MIOpen::CK_upstream``` are the same**! The commits of ```MIOpen::develop``` and ```MIOpen::CK_upstream``` may be different, but using ```git diff develop CK_upstream``` should show zero difference.

### Update ```CK::master```
* Merge CK PRs into ```CK::develop``` (OK to squash)
* Create PR from ```CK::develop``` into ```CK::master```, and merge (No squash, to keep commit history)

## Sync Upstream: from ```CK::master``` to ```MIOpen::CK_upstream```
* Create a new branch (e.g. ```MIOpen::CK_upstream_zzz```) from ```MIOpen::CK_upstream```
* git subtree pull ```MIOpen::CK_upstream_zzz``` from ```CK::master```
  * ```git subtree pull --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git master --squash```
* Create PR from ```MIOpen::CK_upstream_zzz``` into ```MIOpen::CK_upstream```, and merge (No squash, to keep commit history)

## Sync Downstream: from ```MIOpen::CK_upstream``` to ```CK::develop```
* Merge ```MIOpen::develop``` into ```MIOpen::CK_upstream```
* git subtree push ```MIOpen::CK_upstream``` into a CK branch (e.g. ```CK::miopen_downstream_xxx_feature```
  * ```git subtree push --prefix src/composable_kernel/ git@github.com:ROCmSoftwarePlatform/composable_kernel.git miopen_downstream_xxx_feature```
* Create PR from ```CK::miopen_downstream_xxx_feature``` into ```CK::develop```, and merge (No squash, to keep commit history)


# Development Process
## Option 1 (preferred): Develop in ```CK``` first, then upstream to ```MIOpen```
* Create a new branch (e.g. ```CK::yyy_feature```) from ```CK::develop```
* Develop in ```CK::yyy_feature``. Create PR from ```CK::yyy_feature``` into ```CK::develop```, and merge (OK to squash)
* Sync your changes upstream. Follow instructions in "How to Sync | Preparation" and "How to Sync | Sync Upstream"

## Option 2: Develop in ```MIOpen``` first, then downstream to ```CK```
* Create a new branch (e.g. ```MIOpen::xxx_feature```) from ```MIOpen::develop```
* Develop in ```MIOpen::xxx_feature```. Create PR from ```MIOpen::xxx_feature``` into ```MIOpen::develop```, and merge (OK to squash)
* Sync your changes downstream. Follow instructions in "How to Sync | Preparation" and "How to Sync | Sync Downstream"

[
![ck_and_miopen_branch drawio](https://user-images.githubusercontent.com/22615726/138200791-f5dc8da8-a214-4442-8d21-95d15133b194.png)
](url)