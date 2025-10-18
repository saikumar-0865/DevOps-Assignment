# DevOps-Assignment

# **git fetch vs git pull and merge conflict resolution**

1. The `git fetch` command downloads the latest changes from the remote repository but does not modify your local branch, allowing you to review updates safely before merging.  
2. The `git pull` command performs both `git fetch` and `git merge`, automatically updating your local branch with the remote changes.  
3. A merge conflict occurs when two branches modify the same lines in a file.  
4. Git marks these conflicts with `<<<<<<<`, `=======`, and `>>>>>>>` to indicate the conflicting sections.  
5. To resolve the conflict, open the file, manually edit it to keep the correct content, and save it.  
6. Stage the resolved file using `git add <filename>`.  
7. Commit the fix with `git commit -m "Resolved merge conflict"`.  
8. Finally, push the updated branch to the remote repository using `git push`.
