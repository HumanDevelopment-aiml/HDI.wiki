**GIT STAGES:**

1. Step 1: Install git and create a GitHub account.
2. Step 2: Create a local git repository. 
3. Step 3: Add a new file to the repo. 
4. Step 4: Add a file to the staging environment. 
5. Step 5: Create a commit. 
6. Step 6: Create a new branch. 
7. Step 7: Create a new repository on GitHub. 
8. Step 8: Push a branch to GitHub.

**GIT BRANCHES:**

* The main branch should not be edited.
* All need to create their separate local branch and work on it .
* For example: git branch -b krishna/readme //This created a local branch named <Krishna> 
* After their Contribution to the local branch they can give pull requests and merge the local branch with the main branch.
* This makes all the members to work independently and conveniently without affecting the main branch.

**GIT COMMANDS:**

* git config --global user.name "Your name" 
*  git config --global user.email "Your email"  // These commands will set up your identity - Name and Email address. And this information will be used
with every commit.

*  git version  // It is to check which version of Git you are using.

*  git init  // This command will create a blank new repository, and then you can store your source code inside this repository. 

*  git clone <your project URL>  // You will use the Git clone when you need to make a copy on an existing repository. The git clone command internally uses the git init command first and then checks out all its contents.

*  git add your_file_name   // The Git add command will add all the new code files or modified files into your repository. 

*  git branch -b krishna/readme  //  This Creates a new branch called ＜Krishna＞. This does not check out the new branch.

*  git checkout -b krishna/readme  //  This Git command is used to switch between branches.

*  git commit -m "add data sources" README.md   //  The Git commit will add your changes to your local repository.

*  git status  //  The git status command displays the state of the working directory and the staging area. It lets you see which changes have been staged.

*  git push  //  The git push command is used to upload local repository content to a remote repository. 

*  git stash  //  The git stash command can help you to (temporarily but safely) store your uncommitted local changes - and leave you with a clean working copy. 

*  git fetch  //  This command will download all information for commits, refs, etc., so you can review it before applying those changes in your local repository.

*  git rebase origin/main  //  It integrates two branches into a single branch with one exception. You should use the Git rebase command when you have multiple private branches to consolidate into a single branch.

* git merge <branch_name>  //  Git merge helps you to integrate changes from two branches into a single branch. 

*  git stash pop  //  the git stash pop applies your changes to your current working directory but it also deletes the stash from the stash stack.

*  git push -f  //  The git push command is used to upload local repository content to a remote repository. 

*  git checkout README.md  //  This will open the readme file you have created.

*  git diff  //  This is used to compare two git files or branches before you commit or push.

*  git stash show  //  The command git stash show  gives very brief summary of changes of file, but will not show the diff of changes against current HEAD.

*  git pull  //  The Git pull command downloads the content and immediately updates your local repository with the latest content. 

*  git log   //  With the help of the Git log, you can see all the previous commits with the most recent commit appear first.