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




