**Git Stash: Temporarily Save Your Changes**

Now imagine you're working on a new feature, but suddenly your manager asks you to fix an urgent production bug.
Your current feature is not finished. You don't want to commit incomplete code, and you need to switch to another branch.
Git stash temporarily stores your uncommitted changes and gives you a clean working directory and can restore those changes later.

For example:
1.	You're working on a login feature.
2.	You modify three files.
3.	Your manager asks you to fix a critical bug.
4.	You stash your unfinished changes.
5.	You switch to the bugfix branch.
6.	You fix and commit the bug.
7.	You return to your feature branch.
8.	You restore your stashed changes.
That's the purpose of Git stash.

Understand the Git stash workflow
Working Directory -> git stash -> Stash Storage -> Working Directory becomes clean -> Switch branches -> Complete urgent work -> Return to feature -> git stash pop -> Changes restored

**Lab:**

mkdir Git-and-GitHub-Stash
cd Git-and-GitHub-Stash
git init
echo "Application Version 1" > app.txt
git add app.txt
git commit -m "Initial application version"

Let's modify app.txt:
echo "New login functionality" >> app.txt

Create another file:
echo "Login page development" > login.txt

Check Git status:
git status

Expected output will look similar to:
On branch main
Changes not staged for commit:
  modified: app.txt
Untracked files:
  login.txt

You currently have:
•	One modified tracked file.
•	One untracked file.

git stash
Expected output:
Saved working directory and index state WIP on main

git status
You should see:
On branch main
nothing to commit, working tree clean
Working directory clean
Important: By default, git stash saves changes to tracked files, including staged and unstaged modifications. It does not include untracked files.
That means your modified app.txt is stashed, but login.txt may still be present.

Stash untracked files too
To stash both tracked and untracked changes, use:
git stash -u
This option includes untracked files.
For our current demonstration, because the previous ordinary stash didn't include login.txt, the file may still be visible.
git status
If login.txt is still untracked, run:
git stash -u
git status
Expected output:
On branch main
nothing to commit, working tree clean
You have now temporarily stored both the modified tracked file and the untracked file.

Check your stash list
Git can store multiple stashes.
To view them:
git stash list
Example output:
stash@{0}: WIP on main: abc1234 Initial application version
stash@{1}: WIP on main: abc1234 Initial application version
Your exact output may differ.
Understanding the names:
•	stash@{0} — newest stash.
•	stash@{1} — previous stash.
•	stash@{2} — older stash.
Git assigns these references automatically.

Restore changes using git stash apply
Suppose you want to restore the latest stash but keep it in stash storage.
git stash apply
This restores the latest stash.
git status
Your saved changes should return.
Important difference: git stash apply restores the changes but keeps the stash entry in storage.
You can check:
git stash list
The stash should still be listed.

Restore and remove using git stash pop
First, return to a clean working directory if necessary. In this separate demo repository, you can remove the restored changes from the working tree only if you no longer need them, or use a fresh stash entry for the following explanation.
The command is:
git stash pop
It restores the latest stash and removes that stash entry if the restoration succeeds.
Difference between apply and pop
git stash apply
•	Restores saved changes.
•	Keeps the stash entry.
git stash pop
•	Restores saved changes.
•	Removes the stash entry if successful.
This is one of the most common Git interview questions.

Give your stash a meaningful name
Instead of saving a stash with a generic WIP message, you can provide a description:
git stash push -m "Login page development"
Now check:
git stash list
Example:
stash@{0}: On main: Login page development
This makes it easier to identify your saved work.

View changes stored in a stash
To see the changes saved in your latest stash:
git stash show
To see the actual code differences:
git stash show -p
The -p option displays the patch, meaning the detailed changes.
To inspect a particular stash:
git stash show -p stash@{0}

Delete a stash
Sometimes you no longer need a saved stash.
To delete one specific stash:
git stash drop stash@{0}
To remove all stash entries:
git stash clear
Caution
git stash clear removes all stash entries. Don't run it if you still need any saved work.
Important Git stash commands
Command	Purpose
git stash	Save tracked changes
git stash -u	Save tracked and untracked changes
git stash list	List saved stashes
git stash apply	Restore without removing
git stash pop	Restore and remove if successful
git stash push -m "message"	Save with a description
git stash show	View stash summary
git stash show -p	View detailed changes
git stash drop	Delete a particular stash
git stash clear	Delete all stashes

Real-world DevOps example
Imagine you're working in a software company.
Your current branch:
feature-payment
You're developing a payment gateway, but the production team reports a critical issue.
Your workflow might look like this:
Step 1 — Save unfinished payment work
git stash push -u -m "Payment gateway development"
Step 2 — Switch to the bugfix branch
git switch main
git switch -c bugfix-production
Step 3 — Fix and commit the bug
git add .
git commit -m "Fix production issue"
Step 4 — Return to your feature branch
git switch feature-payment
Step 5 — Restore your unfinished work
git stash pop
Your payment development changes are restored.
This lets developers temporarily change tasks without making unnecessary commits.
