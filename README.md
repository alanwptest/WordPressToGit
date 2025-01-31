# WordPressToGit
INSTALLATION & GUIS
With platform specific installers for Git, GitHub also provides the
ease of staying up-to-date with the latest releases of the command
line tool while providing a graphical user interface for day-to-day
interaction, review, and repository synchronization.

GitHub for Windows
https://windows.github.com

GitHub for Mac
https://mac.github.com
1. Clone repository
   2. PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git clone https://github.com/alanwptest/WordPressToGit.git\
   ![img.png](httpsCloneUrl.png)

2. Check all the branches in the repository
   * PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git branch
3. Create new branch off the main branch
   * Branch naming is crucial for keeping organization of new changes either use 
     * feature/[branch name]
     * bug-fix/[branch name] 
     * hot-fix/[branch name]
   * ![img.png](feature.png)
   * PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git branch feature/set-up-git-read-me
4. Switch to branch created for the new addition of code you want to add

   * PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git checkout feature/set-up-git-read-me
5. Optional* use git status to verify you are on the correct branch
   * Switched to branch 'feature/set-up-git-read-me'
      M       README.md
      PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git status
      On branch feature/set-up-git-read-me
      Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
      modified:   README.md

   * no changes added to commit (use "git add" and/or "git commit -a")
6. Once code is completed you must commit and add a valid git message (sumarize the changes you made in less than 10 words)
   * commit messages provide record and helps pull request approver understand changes you are trying to push
   * you can make as many commits as you want*
   * PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git commit -m "set up read me for devs"
7. Once all your commits are done and ready to push changes, you must push changes to github so you can create a pull request and lead can approve changes to merge to main branch
   * PS C:\Users\Alan Barrows\cobalt\WordPressToGit> git push feature/set-up-git-read-me

