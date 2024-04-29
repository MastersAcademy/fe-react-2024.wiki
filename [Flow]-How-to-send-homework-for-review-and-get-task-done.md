## Prerequisite. 
This setup should be done during 1st task, so you can find the step-by-step procedure in the 1st task description
### You have two remote repositories connected to your local repository:
- MA repository (origin) **<-- only for pulling some important updates from the mentors**

- Students personal repository (my) **<-- all your home tasks review will be occurring here**

You can check it by the command `git remote -v`. Approx output is
```bash
my      git@github.com:vladyslav-yermolin-moc/fe-course-basic-2023.git (fetch)
my      git@github.com:vladyslav-yermolin-moc/fe-course-basic-2023.git (push)
origin  git@github.com:MastersAcademy/fe-course-basic-2023.git (fetch)
origin  git@github.com:MastersAcademy/fe-course-basic-2023.git (push)
```
### Deploys in your remote repo is set up
- Actions are enabled and deployment is set up from actions, not from the branch
- Pattern `task/**` is added to git-hub-pages env
- The rules for your `main` branch are set up

## How to start your work

1. Get familiar with the task on the GitHub issue.

2. Go to your local repo, switch to the main branch, and update it with the latest merged task. 
[Optional] If you get a mentor notification, or it is stated in the task description (`Pull the update from the moc repo`), update your main from the origin (MA repo).
```
git checkout main
git pull my
# optional git pull origin
```

3. Create a branch with the name from the task description:
```
git checkout -b task/01-setup
```

## How to send your work to review

4. Do the task in this branch. Add changes to the commit, and make the commit (here are the commands, you can use your IDE for it)
```
git add .
git commit -m "Task-01: Added About section"
```

5. Push the task to your remote repo:
```
git push my --set-upstream origin task/01-setup
```

6. Go to GitHub and create a pull-request.**During this course all your work will be in your repo only.**

7. Add the name to your PR in a format: `[Task-number] Student name - task title`. Example:
`[Task-1] Vlad Yermolin - Project setup, About section.`

8. Add the link to your deployed branch, or make sure, that GitHub added it
![image](https://github.com/MastersAcademy/fe-react-2024/assets/98031768/29359935-b146-4174-8c6d-42825d62284d)


9. Copy the acceptance criteria from the issue to your PR description. This is the right moment to check, have you done everything? Go to the "Files changed" tab and check. This is exactly what your mentor will see. 

10. Add your mentor to the PR as a reviewer and hit the "Create pull request" button. If you don't, your mentor won't receive a notification email, which could significantly delay the review process.
![image](https://github.com/vladyslav-yermolin-moc/react-mentors-test-2024/assets/98031768/820f94c8-9ef2-48f5-a465-04dc151d9bf8)

## How to fix the comments of your mentor

11. When you receive an email about comments from your mentor, go to PR and check them all. If you understand, what you have to fix, you can react to the comment by 👍 or ❤️ emoji. If you don't get it, ask your question in the comment thread.

12. In your local repo do your fixes, commit them, and push to your remote branch. They will appear in the PR automatically.

13. Go to the "Files changed" tab and check, are all your fixes in place. If so, add the comment "fixed" to every mentor's comment. **Please don't resolve the comments, the mentor will do it on his own!**

14. Re-request a review from the mentor by clicking 
![image](https://github.com/MastersAcademy/fe-react-2024/assets/98031768/05cfa3e7-c7a6-4a96-b69e-f568110e6aaa)

15. In the end, when the mentor has approved your changes, you or the mentor merge them into the main branch. 