22/08/2026 Changes

1. Cloning the Repository
The repository was cloned from GitHub to the local computer using the following command:

git clone https://github.com/YOUR-USERNAME/Software-Versioning-Lab.git

The git clone command creates a local copy of the GitHub repository that can be modified and managed using Git.

2. Creating a New Branch
A new branch named feature-update was created using:

git checkout -b feature-update

The branch was created to allow changes to be developed separately from the main branch.
The current branch was verified using:
git branch

3. Modifying README.md
The README.md file was modified to include my name and more laboratory information.

The changes included:
Student name
Course and section
Laboratory title
Laboratory objectives
Laboratory description

4. Adding Changes
The modified files were added to the Git staging area using:

git add .

The status of the repository was then checked using:

git status

5. Committing Changes
The changes were committed using the required commit message:

git commit -m "Updated README with laboratory information"

6. Pushing the Branch
The feature-update branch was pushed to GitHub using:

git push origin feature-update

7. Creating a Pull Request

A Pull Request was created on GitHub from:
feature-update -> main
