# Introduction
- This part explains how to set up the github repository that you will BOTH be using during the labs
- It is very important to use the git tool, it's highly recommanded to read first [Introduction to Git](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Git-Introduction-to-Git)
- Only ONE person needs to perform the initialization of the github repository, this person will have to follow the steps in [Computer1's section](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Git-Setting-up-git-for-TPs#-computer-1)
- The other person will have to follow the steps in [Computer2's section](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Git-Setting-up-git-for-TPs#-computer-2)
- ⚠ The two members of the group must create github account if they do not yet own one

# Github Classroom
- go to [github classroom - Join Classroom 2023](https://classroom.github.com/a/akLhtKgn) and sign in
- select among the name list your name, ask for an assistant if you do not find your name 
- do not pay attention to created repository, this one will not be used
  <p float="left">
    <img src="https://raw.githubusercontent.com/wiki/epfl-mobots/MICRO-315-TPs-Student/pictures/git/1.PNG" alt="drawing" width="500"/>
  </p>
- go to [github classroom - TPs 2023](https://classroom.github.com/a/bQXcK75Z)
- your team's name is: group_SCIPER1_SCIPER2
- create a team if none of your group has already created it in github classroom, otherwise join it
- click on `Accept this assignment`
- a repository under https://github.com/EPFL-MICRO-315/tps-2023-group_123456_789123 should have now be created

# 💻 Computer 1
## Part 1
- Launch a terminal in the Workplace_EPuck2 directory
  - on Windows, launch git bash (and not cmd or powershell) with right click in the right directory
    <p float="left">
      <img src="https://raw.githubusercontent.com/wiki/epfl-mobots/MICRO-315-TPs-Student/pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
  - on Linux and MacOS, launch any terminal you prefer
- Clone the repository in the Workplace
  ```
  git clone https://github.com/epfl-mobots/MICRO-315-TPs-Student TPs
  cd TPs
  ```
- Let's check the already existing remote
  ```
  $ git remote -v
  origin        https://github.com/epfl-mobots/MICRO-315-TPs-Student (fetch)
  origin        https://github.com/epfl-mobots/MICRO-315-TPs-Student (push)
  ```
  - As we can see, there is one remote named **origin** pointing to the url of the cloned repository
  - in this case, the remote named **origin** will be used by default when doing push/pull
  - However, you have no right to push (write) anything on this github repository
  - The goal is to have a repository you own in which you are administrators
  - 💡 A **remote** is a version of repository stored elsewhere, usually on a server 
- First rename the remote **origin** to **upstream**, 
- Rename the **origin** remote into **upstream** -> https://github.com/epfl-mobots/MICRO-315-TPs-Student is no longer the default remote
  ```
  $ git remote rename origin upstream
  $ git remote -v
  upstream      https://github.com/epfl-mobots/MICRO-315-TPs-Student (fetch)
  upstream      https://github.com/epfl-mobots/MICRO-315-TPs-Student (push)
  ```
## Part 2
- Now create the github repository which will store your work's group during the labs
  - ⚠ Create ONLY ONE github repository per group
  - In fact there is no point having two repositories per group, one repository per group will makes sharing of your work much easier
  - Click on `New Repository`
    <p float="left">
      <img src="https://raw.githubusercontent.com/wiki/epfl-mobots/MICRO-315-TPs-Student/pictures/git/new_repo_1.PNG" alt="drawing" width="650"/>
    </p>
  - Name it as you wish, for instance **MICRO-315-TPs**
    <p float="left">
      <img src="https://raw.githubusercontent.com/wiki/epfl-mobots/MICRO-315-TPs-Student/pictures/git/new_repo_2.PNG" alt="drawing" width="600"/>
    </p>
  - Add your workmate in the collaborator list
    <p float="left">
      <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/blob/TP1_Exercise/pictures/collaborator.PNG" alt="drawing" width="700"/>
    </p>
    
  - your workmate will receive an invitation by e-mail that he must accept
  - That's it !
  - 💡 Ignore github's tips on quick setup
## Part 3
- Specify a new remote origin repository, replace the github link with the one of your repo
  ```
  $ git remote add origin https://github.com/username/MICRO-315-TPs
  ```
- Verify the new remotes
  ```
  $ git remote -v
  origin          https://github.com/username/TPs (fetch)
  origin          https://github.com/username/TPs (push)
  upstream        https://github.com/epfl-mobots/MICRO-315-TPs-Student (fetch)
  upstream        https://github.com/epfl-mobots/MICRO-315-TPs-Student (push)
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
  remote:      https://github.com/username/TPs/pull/new/TP1_Exercise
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
  [remote "upstream"]
          url = https://github.com/epfl-mobots/MICRO-315-TPs-Student
          fetch = +refs/heads/*:refs/remotes/upstream/*
  [branch "main"]
          remote = origin
          merge = refs/heads/main
  [remote "origin"]
          url = https://github.com/username/TPs
          fetch = +refs/heads/*:refs/remotes/origin/*
  [branch "TP1_Exercise"]
          remote = origin
          merge = refs/heads/TP1_Exercise
  ```
  - This config file is one of the main git config files,
  - It is local to your copy of the repository, thus a clone of https://github.com/username/TPs won't contain the content .git/config
  - This file tells us many things
  - In this case, the branches **main** and **TP1_Exercise**'s are tracking **origin**
  - This means you don't have to specify the remote when performing a `git push main` or `git push TP1_Exercise` 
# 💻 Computer 2
- Execute this steps only once the work on computer 1 is over
- Launch a terminal in the Workplace_EPuck2 directory
  - on Windows, launch git bash (and not cmd or powershell) with right click in the right directory
    <p float="left">
      <img src="https://raw.githubusercontent.com/wiki/epfl-mobots/MICRO-315-TPs-Student/pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
- Clone your workmate repository
  ```
  & git clone https://github.com/username/TPs
  ```
- Add the remote pointing to https://github.com/epfl-mobots/MICRO-315-TPs-Student
  ```
  & git remote add upstream https://github.com/epfl-mobots/MICRO-315-TPs-Student
  ```
- Verify the content of the file .git/config
  ```
  [core]
          repositoryformatversion = 0
          filemode = false
          bare = false
          logallrefupdates = true
          symlinks = false
          ignorecase = true
  [remote "upstream"]
          url = https://github.com/epfl-mobots/MICRO-315-TPs-Student
          fetch = +refs/heads/*:refs/remotes/upstream/*
  [branch "main"]
          remote = origin
          merge = refs/heads/main
  [remote "origin"]
          url = https://github.com/username/TPs
          fetch = +refs/heads/*:refs/remotes/origin/*
  [branch "TP1_Exercise"]
          remote = origin
          merge = refs/heads/TP1_Exercise
  ```
- Checkout to TP1_Exercise branch which should automatically track the remote **origin**
  ```
  $ git checkout TP1_Exercise
  Switched to a new branch 'TP1_Exercise'
  branch 'TP1_Exercise' set up to track 'origin/TP1_Exercise'.
  ```
# 💡 Further readings
- Congratulations, you have successfully set up your TPs' environment
- You can now go back to [TP1 - Part 5](https://github.com/epfl-mobots/MICRO-315-TPs-Student/tree/TP1_Exercise#part-5---stm32f4-microcontroller-and-gpio-configuration)