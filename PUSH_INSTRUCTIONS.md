# Instructions to Push GitHub Profile README

## Step 1: Create the GitHub Repository
1. Go to: https://github.com/new
2. Repository name: **Heet0001** (must match your GitHub username exactly)
3. Make it **Public**
4. **DO NOT** check any boxes (no README, .gitignore, or license)
5. Click **"Create repository"**

## Step 2: Push Your README

After creating the repository, run these commands in this directory:

```powershell
cd "D:\Coding\PROJECTS\Github.Readme"
git remote add origin https://github.com/Heet0001/Heet0001.git
git push -u origin main
```

## Important Notes:
- ✅ The repository name **must match your GitHub username exactly** (`Heet0001`)
- ✅ The repository **must be Public**
- ✅ The README.md file should be in the **root** of the repository (which it already is)
- ✅ Once pushed, your profile README will appear at: https://github.com/Heet0001

## Alternative: Using SSH (if you have SSH keys set up)
If you prefer SSH instead of HTTPS:
```powershell
git remote add origin git@github.com:Heet0001/Heet0001.git
git push -u origin main
```
