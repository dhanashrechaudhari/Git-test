# Git and Gitlab practical assignment
## Main Task: GitHub & GitLab Collaboration & Workflow Setup
You are part of a DevOps team working on two different platforms –
GitHub
and
GitLab

Your team wants to ensure smooth development, proper access control, and repository mirroring between the two platforms.

## Part 1: GitHub Tasks
### Subtask 1: Repository Setup
Create two repositories on GitHub:
- One public 
![](img/1.png)
![](img/2.png)

- One private
![](img/3.png)
![](img/4.png)

### Subtask 2: Local Development
- Clone both repos on yourlocal machine using HTTPS.
![](img/5.png)
![](img/6.png)

- In the private repo: Create a branch called dev.
![](img/7.png)

- Add a few files (e.g.,indexhtml, readme.md) and make at least two commits.
![](img/8.png)
![](img/9.png)
![](img/10.png)
![](img/11.png)

- Push the dev branch to GitHub.
![](img/12.png)

### Subtask 3: Collaboration Workflow
- On GitHub, create a Pull Request (PR) to merge dev into main.
![](img/13.png)
![](img/14.png)

- Review and merge the PR.
![](img/15.png)
![](img/16.png)

- Verify that changes are reflected in the main branch after merging.
![](img/17.png)

## Part 2: GitLab Tasks
### Subtask 4: GitLab Repository Setup
- Create a private repository on GitLab.
![](img1/1.png)

- Clone it on your local machine using SSH (not HTTPS). 
![](img1/2.png)

- Create a simple project structure (e.g., src/app.py,docs/guide.md).
![](img1/3.png)
![](img1/4.png)

### Subtask 5: Repository Mirroring
- Create a mirror setup:Set the GitHub private repo as the mirror of your GitLab repo.
![](img1/5.png)
![](img1/6.png)
![](img1/7.png)
![](img1/8.png)
![](img1/9.png)

- Push some changes to GitLab and verify if the changes reflect in GitHub automatically.
![](img1/10.png)

### Subtask 6: Access Control
- Invite your friend to the GitLab private repository: Assign them the Guest role initially, observe the access.
![](img1/11.png)
![](img1/12.png)
- Then change their role to
Developer, and let them push one file.
![](img1/13.png)


