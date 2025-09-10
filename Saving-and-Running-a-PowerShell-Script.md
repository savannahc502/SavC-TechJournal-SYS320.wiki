# Saving a PowerShell Script

Use any text editor and write the script. Write lines with appropriate spacing, though PowerShell is much more forgiving in formatting than bash. 

Save the files with a ".ps1" file extension. 

# Editing Policy

Make sure that you can execute policy. 

Open PowerShell as an Administrator and run: 
```
Set-ExecutionPolicy RemoteSigned
```

# Running the Script

Navigate to the script location using the `cd` command. 

Run the script by prefacing it with `.\`, for example: `.\test.ps1`
