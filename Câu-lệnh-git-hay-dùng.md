1. (git add file) để thêm file vào staging
2. (git rm --cached file) để xóa file khỏi staging
3. (git commit -m "message ") để commit với -m là message 
4. (git commit -a -m "message " ) để tự động lấy tất cả lên staging để commit luôn
5. (git commit --amend -a ) --amend để thay đổi commit và combine với commit trước. và -a để không phải gọi (git add .)
6. (git remote add origin https:......) để connect remote repository và local repository
7. (git push -u origin nameBranch ) với -u là Upstream để push
8. (git push --force nameBranch ) cho phép override lịch sử của remote
Sử dụng khi version mà ta sử dụng để push lên remote nhỏ hơn version của commit mới nhất trên remote. Nhưng ko nên dùng vì khi dùng thì ví dụ ở remote có 100 commit thì nó sẽ xóa toàn bộ và ghi lại bởi commit ghi đè này.
9. (git log )để lấy các commit history
10. (git log --oneline ) sẽ hiển thị gọn hơn và chỉ lấy commit của branch hiện tại.
11. (git branch) sẽ list ra tất cả các branch hiện tại đang có.
12. (git branch B2) tạo branch B1
13. (git branch B2 C1) tạo branch B2 clone từ nhánh B1
14. git diff HEAD - Shows what has changed since the last commit.
15. git diff HEAD^ - Shows what has changed since the commit before the latest commit.
16. git diff --cached - Show what has been added to the index via git add but not yet committed.
17. git diff - Show what has changed but hasn't been added to the index yet via git add.
18. (git log --stat --summary) xem tổng quan về tất cả các commit và thay đổi
19. (git checkout id_commit -- nameFile) nếu phục hồi tất cả theo commit_id này thì nameFile là dấu chấm .
20. (git restore --staged nameFile) để xóa file đó khỏi staging
21. (git diff id_commit1 id_commit2 --stat) sẽ so sánh sự khác nhau 2 commit 
22. (git checkout fileName) để khôi phục và xóa file khỏi staging
23. (git checkout -- *.html ) phục hồi và sẽ xóa tất cả các file html khỏi staging
24. (git merge nameBranch) merge nhánh nameBranch vào nhánh hiện tại (lưu lại lịch sử theo thời gian)
25. (git rebase name) rebase nhánh name vào branch hiện tại (cũng là phương pháp merge nhưng phương pháp này sẽ rebase nhánh name về với history cơ sở chung và sau đó merge với phần sau của nhánh hiện tại

26. (git merge nameBranch --no-ff ) sẽ merge branch một cách rõ ràng bằng cách tạo commit ra ngoài và đi vào lại để dễ dàng theo dõi và kiểm soát\
no ff là no fast forward

27. (git reset commitID) sẽ xóa toàn bộ lịch sử sau commitID

28. git remote add origin https://github.com/nyubblue/jquery_js_topic.git
ở đây origin là tên đặt tùy ý nhưng thường người ta dùng tên chung này

29. git remote 
hiển thị remote kết nối

30. git remote -v hiển thị các remote kết nối

31. git push -u origin master
để push lên nhánh master và -u là upstream để lần sau chỉ cần gõ git push là nó sẽ tự động làm

32. Để tạo branch ở local và push lên repository
step1: create branch ở local : git checkout -b newBranch hoặc git branch newBranch
step2: git checkout newBranch
step3: Pushing a local branch to remote¶
       git push -u origin newBranch
33. Lấy về dùng:
git fetch 
git checkout <branch-name>

34. tạo tự động branch tới remote: Nó có thể được thực hiện với sự trợ giúp của cấu hình push.default, bằng cách đặt nó thành hiện tại theo cách sau:
            git config --global push.default current
            git push -u

35. How to Delete a Remote Branch in Git¶
        git push origin --delete <branch-name>

36. Để quay lại tạm thời 1 commit cũ để lấy code cũ:
        `git checkout <sha1-commit-hash>`
37. The command above will detach your HEAD, that is, leave you with no branch checked out. To make commits after detaching from your branch, you need to create a new branch on the basis of that commit by using the command below:
        `git switch -c <new-branch-name>`
         Ở đây có thể kết hợp với N.36 để tạo new branch mới sẽ tách riêng HEAD làm 1 branch (ko checkout từ branch đang đứng mà tách riêng , tạo commit riêng
38. Có thể dùng kết hợp N.36 và N.37 như sau (Instead of using the 2 commands above, you can run the command below to create a new branch on the basis of an older commit :)
git checkout -b <new-branch-name> <sha1-commit-hash>

39. If you want to delete the recent commits existing only on your local repository, run the command below:
       `git reset --hard <sha1-commit-hash>`
If there are changes that you want to keep, act as follows 👍 
👍 git stash

👍 git reset --hard <sha1-commit-hash>

👍 git stash pop

49. Type the option which will stash your untracked files.
   git stash -u
Hoặc delete all các file: git stash clear

50. Show the changes in the cache or index against the current HEAD.
    git diff --cached

51. so sánh conflict giữa 2 branch 👍  git diff source-branch target-branch


52. Remove the published commits¶ 👍 git push --force origin HEAD
--force overwrites the remote branch on the basis of your local branch. It destroys all the pushed changes made by other developers. It refers to the changes that you don't have in your local branch.

👍git push --force-with-lease origin HEAD
--force-with-lease is considered a safer option that will not overwrite the work done on the remote branch in case more commits were attached to it (for instance, by another developer). Moreover, it helps you to avoid overwriting another developer's.

53. Revert the published commits¶
If you have published your work and don't want to reset the branch, you can revert the commits. Use git revert so as not to rewrite any history:
👍git revert <sha1-commit-hash>

54.If you don't want to add a separate commit for revert, after reverting you can run git rebase in the interactive mode to combine the latest commit with the commit of the revert. To learn how to do that check out How to Combine Multiple Git Commits into One.
 git rebase -i HEAD~2

55. Deleting remote branch¶ 👍git push origin --delete <branch-name>

56. Giải quyết conflict ở git command line: 👎 
VD:

here is some content not affected by the conflict
<<<<<<< master
this is conflicted text from master
=======
this is conflicted text from stage branch

🥇 The ======= marks is the center of the conflict. The content between the center and the HEAD line is the content existing in the current branch master that the HEAD reference is pointing to
🥇git status🥇	Helps find out conflicted files.
🥇git log --merge🥇	Creates a log with a list of commits having conflict between the merging branches.

Trường hợp muốn xóa lệnh git add . thì ta dùng 💯 git reset --mixed💯
Thoát khỏi quá trình hợp nhất và trả nhánh về trạng thái trước khi nó bắt đầu. 🥇 git merge --abort🥇
Resets conflicted files to a known good state. 🔢 git reset🔢








