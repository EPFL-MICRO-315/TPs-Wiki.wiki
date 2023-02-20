# Introduction
- This part explains how to set up the GitHub repository that you will BOTH be using during the labs
- It is very important to use the git tool, it's highly recommended to read first [Introduction to Git](Git-Introduction-to-Git)
- ⚠ The two members of the group must create GitHub account if they do not yet own one
- ⚠ you should be in a group of two before going any further in this document!
- ⚠ the **lab groups** are the same as for the **mini-projet** groups

# 🏫 GitHub Classroom (This should have been done already : skip to "Steps to do on each computers")
- go to [github classroom - TPs 2023](https://classroom.github.com/a/bQXcK75Z) and sign in
- select among the name list your name, ask for an assistant if you do not find your name
# 🏫 GitHub Classroom
- go to [github classroom - Join Classroom 2023](https://classroom.github.com/a/SKlplmz8) and sign in
- select among the name list your name, ask for an assistant if you do not find your name 
- do not pay attention to the created repository, this one will not be used
  <p float="left">
    <img src="pictures/git/1.PNG" alt="drawing" width="500"/>
  </p>

- go to [github classroom - TPs 2023](https://classroom.github.com/a/bQXcK75Z) and sign in
- your team's name is: group-name1-name2
- create a team if none of your group has already created it in GitHub classroom, otherwise join it
- click on `Accept this assignment`
- a repository under https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 should have now be created

# 💻 Steps to do on each computers
## Part 1
- Launch a terminal in the Workplace_EPuck2 directory
  - on Windows, launch git bash (and not cmd or PowerShell) with right click in the right directory
    <p float="left">
      <img src="pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
  - on Linux and MacOS, launch any terminal you prefer
- Clone the repository GitHub classroom have created for you (https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2) in the Workplace
  ```
  git clone https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 TPs
  cd TPs
  ```
- Let's check the already existing remote
  ```
  $ git remote -v
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (fetch)
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (push)
  ```
  - As we can see, there is one remote named **origin** pointing to the URL of the cloned repository
  - in this case, the remote named **origin** will be used by default when doing push/pull
  - 💡 A **remote** is a version of repository stored elsewhere, usually on a server 

## Part 2
- Specify another remote repository named reference, this new remote is where you will fetch the Solutions and Exercises of the TPs
  ```
  $ git remote add reference https://github.com/EPFL-MICRO-315/TPs-Student
  ```
- Verify the new remotes
  ```
  $ git remote -v
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (fetch)
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (push)
  reference     https://github.com/EPFL-MICRO-315/TPs-Student (fetch)
  reference     https://github.com/EPFL-MICRO-315/TPs-Student (push)
  ```
- Checkout to TP1_Exercise branch and push the changes to your repo
  ```
  $ git checkout TP1_Exercise
  Switched to a new branch 'TP1_Exercise'
  branch 'TP1_Exercise' set up to track 'upstream/TP1_Exercise'.
  $ git push -u origin
  Enumerating objects: 38, done.
  Counting objects: 100% (38/38), done.
  Delta compression using up to 4 threads
  Compressing objects: 100% (27/27), done.
  Writing objects: 100% (35/35), 315.13 KiB | 78.78 MiB/s, done.
  Total 35 (delta 5), reused 34 (delta 5), pack-reused 0
  remote: Resolving deltas: 100% (5/5), done.
  remote:
  remote: Create a pull request for 'TP1_Exercise' on GitHub by visiting:
  remote:      https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2/pull/new/TP1_Exercise
  remote:
  To https://github.com/username/TPs
   * [new branch]      TP1_Exercise -> TP1_Exercise
  branch 'TP1_Exercise' set up to track 'origin/TP1_Exercise'. <----- The branch now tracks origin as specified by git push -u origin !!
  ```
- As a final check, verify the content of the file .git/config
  ```
  [core]
          repositoryformatversion = 0
          filemode = false
          bare = false
          logallrefupdates = true
          symlinks = false
          ignorecase = true
  [remote "reference"]
          url = https://github.com/EPFL-MICRO-315/TPs-Student
          fetch = +refs/heads/*:refs/remotes/upstream/*
  [branch "main"]
          remote = origin
          merge = refs/heads/main
  [remote "origin"]
          url = https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2
          fetch = +refs/heads/*:refs/remotes/origin/*
  [branch "TP1_Exercise"]
          remote = origin
          merge = refs/heads/TP1_Exercise
  ```
  - This config file is one of the main git config files,
  - It is local to your copy of the repository, thus a clone of https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 won't contain the content .git/config
  - That is why those steps must be performed on every computer to be used
  - This file tells us many things, in this case the branches **main** and **TP1_Exercise**'s are tracking **origin**
  - This means you don't have to specify the remote when performing a `git push main` or `git push TP1_Exercise` 

# 💡 Further readings
- Congratulations, you have successfully set up your TPs' environment
- You can now go back to [TP1 - Part 5](https://github.com/EPFL-MICRO-315/TPs-Student/tree/TP1_Exercise#part-5---stm32f4-microcontroller-and-gpio-configuration)