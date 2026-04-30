---
aliases: 9dd479aa-582c-4825-8915-1cbda0b52f82
modified: 2026-02-17 11:15:18
---
### 1. **Clone the repository**
If you haven't cloned the repository yet, use:
`git clone <repository-url>`
### 2. **Navigate to the repository**
Move into the cloned repository's directory:
`cd <repository-name>`
### 3. **List all branches**
Check if the `development` branch exists:
`git branch -a`
This will list all local and remote branches.
### 4. **Checkout the `development` branch**
To switch to the `development` branch:
`git checkout development`
If the branch exists only remotely, you may need to fetch it first:
`git fetch origin git checkout -b development origin/development`
### 5. **Make your changes**
Now you can edit your files as needed.
### 6. **Commit your changes**
After making your changes, stage and commit them:
`git add . git commit -m "Your commit message"`
### 7. **Push to the `development` branch**
Finally, push your changes to the `development` branch:
`git push origin development`
Now you can work on the `development` branch, committing and pushing your changes.