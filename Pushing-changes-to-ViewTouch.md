# Pushing ViewTouch Code Changes To GitHub

A simple git tutorial for getting started:
	http://rogerdudler.github.io/git-guide/   
A more detailed understanding of git: 
	https://git-scm.com/book/en/v2  
Jack's favorite:
	https://nuclearsquid.com/writings/git-tricks-tips-workflows/  

The following assumes one already has a local cloned repository and has made a source file modification.  
cd to  one directory above the build directory.  (This is a one-time step.)    
Create a text file ".gitignore" at the top level of your repo, one directory above the build directory  
`touch .gitignore`  

Insert these two lines and a linefeed into .gitignore so git will ignore the /build and /dat directories.  
    build  
    dat  

clear the cache

`git rm -r --cached build`  
`git rm -r --cached dat`

Add and commit .gitignore  
Add and commit build.h  

More about gitignore at https://help.github.com/articles/ignoring-files/

git status -- lists changed source files and offers clues about what to do next  
git diff -- shows code changes (optional)  
git add (name) ... -- stage changed source files for committing  

To undo staged (added) files:
'git reset HEAD <file>...'   to unstage
or  ``
`git stash`  
`git stash pop`  

`git commit` -- commit staged files
	this opens the text editor to allow entry of a ‘message’ explaining the new code.  
`git commit -m 'your message'` is an alternative to using a text editor.

Now you've updated your local copy (the "master" branch if you haven't forked new branches).  
`git push`  
		username:  
		password:  

`git push origin master` -- updates your branch on the github server ("origin")  
`git push main master` -- updates the main branch on the github server ("main") 

`git stash` is a pull that preserves any changes one has made but not yet pushed  

Review the differences between origin and master  
`git log HEAD..origin/master`
