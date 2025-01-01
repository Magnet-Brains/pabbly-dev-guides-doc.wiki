I'll help you set up branch protection rules and automated workflows for your GitHub repository. Let me break this down into steps:



```yaml
# .github/workflows/branch-cleanup.yml
name: Branch Cleanup

on:
  pull_request:
    types: [closed]
  delete:
    branches:
      - master

jobs:
  delete-branch:
    runs-on: ubuntu-latest
    if: github.event.pull_request.merged == true && github.event.pull_request.base.ref == 'master'
    steps:
      - name: Delete branch
        uses: SvanBoxel/delete-merged-branch@main
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

```

Here's how to set up your repository with the requested workflow:

1. First, set up branch protection rules for both master and staging:
   - Go to your repository → Settings → Branches
   - Under "Branch protection rules" click "Add rule"
   - For each branch (master and staging):
     - Pattern: `master` (or `staging`)
     - Enable "Require pull request reviews before merging"
     - Set required number of approvals (typically 1 or more)
     - Save changes

2. Your workflow process will be:
   ```
   feature-branch → staging → master
   ```
   - Create new feature branch from master
   - Make changes in feature branch
   - Create PR to merge into staging
   - After approval and testing, merge to staging
   - Create PR from staging to master
   - After approval, merge to master

3. I've provided a GitHub Actions workflow file above that will automatically delete feature branches after they're merged to master. Save this file in your repository at `.github/workflows/branch-cleanup.yml`

Additional Recommendations:
1. Consider adding these protection rules:
   - "Require status checks to pass before merging"
   - "Require branches to be up to date before merging"
   - "Do not allow bypassing the above settings"

2. You might also want to:
   - Enforce linear history using "Require linear history"
   - Prevent force pushes using "Prevent force pushes"

Would you like me to explain any part of this setup in more detail or help with additional configuration options?