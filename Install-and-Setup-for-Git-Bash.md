"Git Bash is an application for Microsoft Windows environments which provides an emulation layer for a Git command line experience" [source](https://www.atlassian.com/git/tutorials/git-bash#:~:text=Git%20Bash%20is%20an%20application,operating%20system%20through%20written%20commands).


# Installing Git Bash on Windows

1. Start your Windows VM
2. Download and install GIT from:
 https://git-scm.com/download/win
3. Make sure you have Git Bash checked during installation

4. Continue installation with default selections
6. Launch Git Bash from the Windows Start Menu

# Using Git Bash
6. 'pwd' to see your current working directory
7. Navigate to your GIT Repository in your web browser


   - Copy the HTTPS field under "<> Code" and clone it like on Git Bash as shown here:


```
git clone [link]
```

You should now have your directory! 
```
cd [repository name]
mkdir week01
cd week01
touch firstfile.ps1
nano.exe firstfile.ps1
```

# Git Commit and Push

Setup identity
```
git config --global user.email "your@email" 
git config --global user.name "github username"
```

Push Code
```
git add firstfile.ps1
cd ..
git commit -m "Initial Commit for Week1"
git push # Authenticate login
```