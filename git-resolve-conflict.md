merge master into newbranch 
```xml 
git checkout newbranch

git rebase master

then, resolve file is conflicted

git add filename
*. step
git commit -m "commit"

git push 

*. or step


git rebase --continue

or ignorge : git rebase --inorge

git push origin newbrach -f

with -f <=> --force when history is changed
```
git log --oneline --graph