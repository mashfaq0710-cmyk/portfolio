# Instructions to Push to New GitHub Repository

## Step 1: Commit Current Changes
```bash
git add -A
git commit -m "Update portfolio with all latest changes"
```

## Step 2: Create New Repository on GitHub
1. Go to https://github.com/new
2. Create a new repository (e.g., "portfolio" or "ashfaq-portfolio")
3. **DO NOT** initialize with README, .gitignore, or license
4. Copy the repository URL (e.g., `https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git`)

## Step 3: Remove Old Remote and Add New One
```bash
# Remove the old remote
git remote remove origin

# Add your new repository as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Or if using SSH:
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO_NAME.git
```

## Step 4: Push to New Repository
```bash
# Push all branches to new repository
git push -u origin main

# If main branch doesn't exist, use:
git push -u origin master
```

## Alternative: Push to New Account Without Removing Old Remote
If you want to keep the old remote and add a new one:
```bash
# Add new remote with different name
git remote add new-origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to new remote
git push -u new-origin main
```

## Note:
- Replace `YOUR_USERNAME` with your actual GitHub username
- Replace `YOUR_REPO_NAME` with your actual repository name
- Make sure you're authenticated with the new GitHub account (use `gh auth login` or configure SSH keys)
