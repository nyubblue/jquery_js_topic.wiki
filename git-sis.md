```xml
gitk 
```
su dung de view tree history

```xml
git checkout -- namefile.html
```
su dung de xoa bo unchange cho namefile.html at working

```xml
git reset HEAD namefile.html
or
git reset namefile.html
``` 
using unstaged for file
```xml
git reset --soft @hashCommit
```
use to return staging of  @hashCommit
```xml
git reset --mixed @hashCommit
```
use to return working of  @hashCommit

```xml
git reset --hard @hashCommit
```
delete commit @hashCommit


```xml
git revert @hashCommit
```
it will create a new commit and clone the changes of @hashCommit 

```xml
create a file is named .gitignorge to don't tracking file or directory
```
delete a folder in remote : git rm -r --cached foldername 

delete a file in remote : git rm --cached filename 

