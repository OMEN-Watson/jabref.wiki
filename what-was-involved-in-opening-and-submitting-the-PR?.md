Opening and submitting a PR (Pull Request) involves a series of steps that allow a contributor to propose changes to a repository. These steps ensure that changes are reviewed and integrated in a controlled and collaborative manner. Here's a general breakdown of what's typically involved:

1. **Fork the Repository**: 
   - If you don't have write access to the repository, you'll typically start by creating a fork. A fork is a copy of the repository under your own GitHub account.

2. **Clone Your Fork**: 
   - Once you have a fork, you'll clone it to your local machine. This allows you to work on the code locally.
     ```bash
     git clone [URL-of-your-fork]
     ```

3. **Create a New Branch**: 
   - Instead of making changes directly to the main or master branch, you'll create a new branch. This keeps your changes isolated and makes the PR process smoother.
     ```bash
     git checkout -b [name-of-your-new-branch]
     ```

4. **Make Your Changes**: 
   - Edit the code, fix the issue, add features, or make any changes you wish to propose.

5. **Commit Your Changes**: 
   - Once you're satisfied, you'll commit your changes. Ensure you write a clear commit message that describes the changes you've made.
     ```bash
     git add .
     git commit -m "Descriptive message about the changes"
     ```

6. **Push to Your Fork**: 
   - Push the changes from your local machine to your fork on GitHub.
     ```bash
     git push origin [name-of-your-new-branch]
     ```

7. **Open a Pull Request (PR)**:
   - Go to the original repository on GitHub.
   - Click on "Pull requests" and then click on "New pull request".
   - Choose your fork and the branch you created as the source for the PR.
   - Review the changes and ensure they are what you intended.
   - Click "Create pull request".
   - Add a descriptive title and comment explaining your changes, why you made them, and any other relevant information that will help maintainers review your contribution.

8. **Code Review**: 
   - Maintainers or other contributors may review your PR and suggest changes or improvements. Engage in the discussion, respond to comments, and be prepared to make revisions if needed.

9. **Resolve Conflicts**: 
   - If there are merge conflicts (i.e., someone else made changes to the same parts of the files), you'll need to resolve them. This might involve pulling the latest changes from the original repo, merging them with your changes, and pushing again.

10. **Merge (by Maintainers)**: 
   - Once the PR is approved, the maintainers of the original repository will merge your changes. Your contribution is now part of the project!

When your tutor asks about "what was involved in opening and submitting the PR", they might be looking for details about the process you followed, any challenges you faced, decisions you made (e.g., why you made certain changes), interactions during the review process, and how you ensured that your changes were correct and effective.