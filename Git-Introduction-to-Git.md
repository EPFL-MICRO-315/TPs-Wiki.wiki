`⚠ wiki page used in TPIntro`

# 🐈 Introduction
- Git is a worldwide professional tool used to version control project, such tools are essential when working in group
- this wiki pages intends to quickly introduce to the basics of git

# 🔭 Some theory
## Commit history
- each person have its own **branch** where he can work independently
- a **commit** is a snapshot of the code
- a **branching** is the process of creating a new independent branch from another by copying its content
- a **merge** is a fusion of 2 branches (e.g: fusion of the work of Bob and Alice)
    <p float="left">
        <img src="pictures/git/commit-history.svg" alt="drawing" width="800"/>
    </p>

## Workflow
- below you can find the typical workflow when using git
    <p float="left">
        <img src="pictures/git/workflow.svg" alt="drawing" width="800"/>
    </p>
    
    - inspired by [https://github.com/pushpankq/Git-Commands-](https://github.com/pushpankq/Git-Commands-)
- **workplace**: files/folders directly accessible from your computer
- **stagging area**: temporary place where are added modified files before beeing committed
- **local repository**: local copy of the repository on your computer
- **remote repository**: repository on a server (e.g: Github, Gitlab, etc)
- 💡 if you don't fully understand this part, don't worry the practical parts will help to clarify

## Remote
- a **remote** is a repository hosted on a server, in opposite with the **local repository** hosted on your computer (thus only accessible by you)
- it is possible to have multiple **remotes** linked to one **local repository**, giving the ability to push/pull/fetch to/from a specific repository

# 🔌 Initiate a git repository locally
## ⚠ Pre-requist
- For students participating in TPs: Install [EPuck2 IDE](https://github.com/EPFL-MICRO-315/TPs-Student/tree/TPIntro_Exercise#part-2---integrated-development-environment-ide)
- Else consult `Installing the IDE` coresponding to your OS in the Wiki Sidebar

## 👉 Create the directory and initiate Git
- In this section, you will mostly use git through the git cli (command line interface) which will teach you the most basic of git operations
- Launch a terminal in the EPuck2_Workplace directory
  - on Windows, launch git bash (and not cmd or powershell) with right click in the right directory
    <p float="left">
      <img src="pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
  - on Linux and MacOS, launch any terminal you prefer
- Let's start by creating a directory called GitIntro into the EPuck2_Workplace, then cd in it
  ```bash
  mkdir GitIntro
  cd GitIntro

  ```
- Initiate a git repository:  by executing
  ```bash
  git init
  
  ```
  - This command creates a hidden folder named .git/ containing all the informations/history of the repository. That's the local repository.

  ```bash
  ls -a

  ```

  <div class="box">output console:<pre> 
  ./  ../  .git/
  </pre></div>

## 👉 Your first commits
- Let's create some files
  ```bash
  # Creates a file named README.md with hello world written in it
  echo "hello world" > README.md

  ```
- Now, stagge and commit the changes to the **local repository**
  ```bash
  # Add all the files and folder modified in the current directory and subdirectories ending with .md
  git add *.md
  # Print the changes to be committed
  git status

  ```

  <div class="box">output console:<pre> 
  On branch master
  
  No commits yet
  
  Changes to be committed:
    (use "git rm --cached <file>..." to unstage)
          new file:   README.md
  </pre></div>

  ```bash
  # Use right commit message form
  # 'CommitMessage' instead "CommitMessage"
  # This will avoid interpretation's problems by git!!
  git commit -m 'First commit!'

  ```
- Let's create some more files and make another commit
  ```bash
  mkdir src
  # README.md will contains goodbye world
  echo "goodbye world" > README.md
  echo "//here is a text line" > src/text1.c
  echo "//here is another text line" > src/text2.c
  # To add every file and folder modified in the current directory and subdirectories
  git add *
  git commit -m 'Created some files'

  ```

## 👉 Rollback to a previous version
- Let's now try to roll back to the latest commit
- First list the previous commits made in the current branch
  ```bash
  git log

  ```

  <div class="box">output console:<pre> 
  commit 70680315a3116628e3c1ee48cd17682b1f8fb6c7 (HEAD -> master)
  Author: Marcus <marcus@epfl.ch>
  Date:   Mon Sep 12 13:07:57 2022 +0200

      Created some files

  commit 0fb0af36998d734e94cc432a404ad72e09c639e6 # the commit we want to roll back to
  Author: Marcus <marcus@epfl.ch>
  Date:   Mon Sep 12 13:03:05 2022 +0200

      First commit!
  </pre></div>

  - the long string after **commit** is the commit's unique ID, in this case 0fb0af36998d734e94cc432a404ad72e09c639e6 (yours will be different)
- Roll back to the first commit

  ```bash
  git checkout 0fb0af36998d734e94cc432a404ad72e09c639e6
  ls -a
  cat README.md

  ```
  - You can see that the repo has now the same content it had when we did our first commit
- Go back to the latest commit (the tip of the branch)
  ```
  git checkout master

  ```
  - Verify with `ls` and `cat README.md`

## 👉 Another branch
- Let's now create a branch
  ```bash  
   # Creates a new branch called "my_branch" and switches to it
  git checkout -b my_branch

  ```
  - You cans see with `ls` and `cat README.md` that this branch has the same content (files and folder) of the previous branch you were in before.
- Let's go back to the master branch and commit some changes by some hypothetical indiviudal named Marcus
  ```bash
  git checkout master
  echo "void main(char argc, char **argv) {}" >> src/text1.c
  git add *
  git commit -m 'Marcus added the main function with arguments'

  ```
- Let's go back to the my_branch branch and commit some changes by some hypothetical individual named Luisa
  ```bash
  git checkout my_branch
  echo "int main() {}" >> src/text1.c
  git add *
  git commit -m 'Luisa added the main function'

  ```

## 👉 Merge the branches
- It's now time to merge the changes made by Luisa with the changes made by Marcus in the master branch

    ⚠ ***That's IMPORTANT to be on the branch (checkout) where the merge must by applied BEFORE to merge!!***
  ```bash
  git checkout master
  git merge my_branch

  ````

  <div class="box">output console:<pre> 
  Auto-merging src/text1.c
  CONFLICT (content): Merge conflict in src/text1.c
  Automatic merge failed; fix conflicts and then commit the result.
  </pre></div>

  - It's perfectly normal to have conflicts at this point, since Marcus and Luisa (2 hypothetical individuals) have modified the same file
- To solve this conflict, we will be using VSCode, giving us a real better view.
- Launch VSCode_EPuck2, open the folder ***GitIntro*** and select the file ***text1.c***.

    <p float="left">
      <img src="pictures/git/git_merge1.PNG" alt="drawing" width="700"/>
    </p>

  - As you can see:
    - Markup `1` indicates that there is change in the folder src
    - Markup `2` indicates that there is 1 "problem"
    - Markup `3` confirms that there is 1 conflict
- Click on `Resolve in Merge Editor`

    <p float="left">
      <img src="pictures/git/git_merge2.PNG" alt="drawing" width="700"/>
    </p>

  - As you can see:
    - Markup `A` indicates that tab for the file `text1.c` is now in mode `Merging`, giving 3 "sub-tabs"
    - Sub-tab `1` containing the incoming branch to merge: `my_branch` 
    - Sub-tab `2` contanining the branch where the merge must be applied: `master` 
    - Sub-tab `3` displaying the result of the merge, at this time everything except the conflict parts.
- In our example the right code should be a mix between both: The type of main function should be `int` but the function should have arguments.
- Then you can click on `Accept Combination` above the conflictual code in sub-tab `1` or `2`
- In the sub-tab `3`, you can see the actual result and you can add further modifications in order to obtain the right final code as below:

    <p float="left">
      <img src="pictures/git/git_merge2b.PNG" alt="drawing" width="700"/>
    </p>
- Click on `Complete Merge` when the result of the merge is satisfactory 
    <p float="left">
      <img src="pictures/git/git_merge3.PNG" alt="drawing" width="700"/>
    </p>
  - The result of the merge being a commit, it is possible to change its default message, then click on `Commit`
- The merge is now complete, let's see the result in repository graph
    <p float="left">
      <img src="pictures/git/git_graph.PNG" alt="drawing" width="700"/>
    </p>

# 🌍 Create a git repository on Github
## ⚠ Pre-requist
- Own a Github account

## 👉 Create a repository
- Log in with your account on https://github.com/, select `Repositories`tab and click on `New`
  <p float="left">
    <img src="pictures/git/new_repo_1.PNG" alt="drawing" width="550"/>
  </p>
- Choose a name for your repository and click on `Create repository` 
  <p float="left">
    <img src="pictures/git/new_repo_3.PNG" alt="drawing" width="550"/>
  </p>
## 👉 Add a remote
- Launch a terminal in the EPuck2_Workplace/GitIntro directory
  - on Windows, launch git bash (and not cmd or powershell) with right click in the right directory
    <p float="left">
      <img src="pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
  - on Linux and MacOS, launch any terminal you prefer
- Add a remote pointing to the newly created github repo to the exist repo GitIntro
- ⚠ Replace **'username'** with the one you have under GitHub
  ```bash
  git remote add origin https://github.com/username/GitIntro.git
  # Push all branches to the remote origin
  git push -u origin --all
  ```
- Verify the content of GitIntro is now on github
  <p float="left">
    <img src="pictures/git/repo_github.PNG" alt="drawing" width="550"/>
  </p>

  - 💡 `1` Here you can select and manage branches
  - 💡 `2` Here you can see the content of the selected branch or commit
- You can now clone your repository wherever you want
  ```bash
  # Go to the WorkplaceEPuck2
  cd ../
  # Clone the repository into GitIntroCopy folder
  git clone https://github.com/<<username>>/GitIntro.git GitIntroCopy
  ```

# Git - Index
- `git clone <url>`: Clone (download) a repository that already exists on GitHub, including all of the files, branches, and commits
- `git status`: Always good to use, this command shows you what branch you're on, what files are in the working or staging directory, and any other important information
- `git branch`: This shows the existing branches in your local repository
git branch <branch-name>: Create a branch from your current location
- `git branch –all`: See all branches, both the local ones on your machine, and the remote tracked branches
- `git checkout <branch-name>`: Switches to the specified branch and updates the working directory
- `git add/rm <file>`: Snapshots the file in preparation for versioning, adding/removing it to the staging area
- `git commit -m '<descriptive message>'`: Records file snapshots permanently in version history
- `git fetch`: Updates your current local repository branch with all new commits from the corresponding remote branch on GitHub
- `git pull`: Updates your current local working branch with all new commits from the corresponding remote branch on GitHub
`git pull` is a combination of `git fetch` and `git merge`
- `git push`: Uploads all local branch commits to the remote
- `git log`: Browse and inspect the evolution of project files
- `git remote -v`: Show the associated remote repositories and their stored name, like origin
- `git reset <file>`: Unstage a file while retaining the changes in working directory
- `git diff`: diff of what is changed but not staged
- `git diff --staged`: diff of what is staged but not yet committed
- `git merge <branch>`: merge the specified branch’s history into the current one
- `git reset –-hard <commit>`: clear staging area, rewrite working tree from specified commit
- `git config -–global user.name “<username>”`: set a name that is identifiable for credit when review version history
- `git config -–global user.email “<email>”`: set an email that will be associated with each history marker
- `.gitignore`: a file specifying any file/folder to be ignored when staging modifications
- `origin`: name given by default to the remote from which the repo was cloned.

# POSIX Shell - Index
- `mkdir <path>`: creates a new directory under **\<path\>**
- `echo <string>`: print to the terminal the **\<string\>** text, this output (as any command line command) can be redirected to a file using `>` or `>>`
    - `echo "hello world" > output`: overwrite the content of **output** file with string **hello world**
    - `echo "hello world" >> output`: append to the end of **output** file the string **hello world**
- `cat <path>`: print to the terminal the content of **\<path\>**, can be redirected as well
- `ls -a`: display the content of the current directory, display also the hidden files/folders

# 💡 Further readings
- [git - the simple guide](https://rogerdudler.github.io/git-guide/)
- [git - guides](https://github.com/git-guides)
- [git - git in VSCode](https://code.visualstudio.com/docs/sourcecontrol/overview)  ***`New`***

