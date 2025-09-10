# Updating GitHub After Web Changes

Firstly, make sure that you're in the directory where the local GitHub repository is stored: 
```
cd "C:\Path\To\Repo" 
```

Pull the latest changes to the directory: 
```
git pull origin main
```

# Updating GitHub After Local Changes 

Stage the Changes:
```
git add .
```
> The . adds all modified and new files. You can also specify files individually like git add myscript.ps1.

Commit Changes: 
```
git commit -m "Describe your changes here"
```

Push to GitHub: 
```
git push origin main
```