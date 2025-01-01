Here's the complete step-by-step guide for your GitHub workflow:

1. Start with New Feature:
   ```bash
   # Make sure you're on master branch first
   git checkout master
   git pull origin master
   
   # Create and switch to new feature branch
   git checkout -b feature/your-feature-name
   ```

2. Work and Commit Changes:
   ```bash
   # Make your changes
   git add .
   git commit -m "Description of your changes"
   
   # Push feature branch to GitHub
   git push origin feature/your-feature-name
   ```

3. Create PR to Staging:
   - Go to GitHub repository
   - Click "New Pull Request"
   - Set:
     - Base branch: `staging`
     - Compare branch: `feature/your-feature-name`
   - Add description of your changes
   - Click "Create Pull Request"

4. Get PR Approved and Merge to Staging:
   - Wait for code review
   - Address any review comments if needed
   - Once approved, click "Merge Pull Request"
   - Your feature branch will be automatically deleted

5. Create PR from Staging to Master:
   - Create new PR
   - Set:
     - Base branch: `master`
     - Compare branch: `staging`
   - Add description (can reference the previous PR)
   - Click "Create Pull Request"

6. Final Approval and Merge:
   - Get required approvals
   - Once approved, click "Merge Pull Request"
   - The changes are now in master

Quick Commands Reference:
```bash
# Check current branch
git branch

# Check remote branches
git branch -r

# Update your local staging/master
git checkout staging
git pull origin staging

git checkout master
git pull origin master

# If you need to sync your branch with staging
git checkout feature/your-feature-name
git merge staging  # Only if you need to update from staging
```

Remember:
- Always pull latest changes before creating new branches
- Make sure your branch name is descriptive (e.g., `feature/add-login`, `feature/fix-payment-bug`)
- Write clear commit messages and PR descriptions
- Double-check the base branch when creating PRs
- Test your changes after merging to staging

Would you like me to explain any part of this process in more detail?