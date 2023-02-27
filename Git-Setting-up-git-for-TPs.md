`⚠ wiki page used in TP1`

# Introduction
- So that the two members of the group can collaborate on their code, but also be able to get help from the assistants, a repository is created in the organization EPFL-MICRO-315 on GitHub. It is dedicated to the group and not visible by other groups.
- The repository access must be configured on each computers used by the students in the group
- As it is mandatory to use the git tool, it's highly recommended to read first [Introduction to Git](Git-Introduction-to-Git)
- ⚠ The two members of the group must create GitHub account if they do not yet own one
- ⚠ you should be in a group of two before going any further in this document!
- ⚠ the **lab groups** are the same as for the **mini-projet** groups
# 🏫 Set up the GitHub repository in the EPFL-MICRO-315 organization
> ⚠ This should normally have already been done. If not then continue reading, otherwise skip to [Steps to do on each computers](#-steps-to-do-on-each-computers)

## Part 1 - Join the Classroom
- [Join the GitHub Classroom 2023](https://classroom.github.com/a/SKlplmz8) and sign in if necessary.
- ⚠ **ONLY** the very first time you will have a request to **Autorize Github Classroom** to exchange with Github as below
  <p float="left">
    <img src="pictures/classroom/AuthorizeGithubClassroom.PNG" alt="drawing" width="500"/>
  </p>

  - If that is the case then `Autorize GitHub Classroom`
- Find your name in the list of identifiers and select it.
  <p float="left">
    <img src="pictures/classroom/JoinClassroom.PNG" alt="drawing" width="500"/>
  </p>

  - ⚠ If you don't find it then contact one of these assistants: Antoine, Matthieu or Dany
- You will then be prompted to join a team, just click `Join` on the only existing team, called **Classroom-2023**. Do not pay attention to the created repository, because it is private and you don't have access and this one will not be used.
- You can close this web page.

## Part 2 - Create your group
- [Create or select your group for the TPs 2023](https://classroom.github.com/a/bQXcK75Z) and sign in if necessary.
  <p float="left">
    <img src="pictures/classroom/CreateOrSelectGroup.PNG" alt="drawing" width="500"/>
  </p>

  - Team's name form is: `group-name1-name2`. Search if your group name already exists
  - if so `Join` it.
  - Otherwise, create your new team (with the right name form !) using your last names
  <p float="left">
    <img src="pictures/classroom/AcceptTPs2023.PNG" alt="drawing" width="500"/>
  </p>

  - click on `Accept this assignment`
  <p float="left">
    <img src="pictures/classroom/WaitConfiguration.PNG" alt="drawing" width="500"/>
  </p>

- Refresh this web page

  <p float="left">
    <img src="pictures/classroom/Ready.PNG" alt="drawing" width="500"/>
  </p>

  - The group's repository should have now be created in the `https://github.com/EPFL-MICRO-315` organization
- Click on this repository link to get started. This repository can also be found in your own Github page, under "organizations" you should find "EPFL-MICRO-315", and in that organization your repository
- In the repository, there is a link to get started with TP1 !

# 💻 Steps to do on each computers
## Part 1 - Clone your group repository
- Launch a terminal in the `Workplace_EPuck2` directory
  - on Windows, launch git bash (and not cmd or PowerShell) with right click in the right directory
    <p float="left">
      <img src="pictures/git/git_bash.PNG" alt="drawing" width="330"/>
    </p>
  - on Linux and MacOS, launch any terminal you prefer
- Clone the repository GitHub classroom have created for you in your Workplace
 - ⚠ Replace `https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2` with your group repository name
  ```bash
  git clone https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 TPs
  cd TPs
  ```
- Let's check the already existing remote
  ```bash
  $ git remote -v
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (fetch)
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (push)
  ```
  - As we can see, there is one remote named **origin** pointing to the URL of the cloned repository
  - in this case, the remote named **origin** will be used by default when doing push/pull
  - 💡 A **remote** is a version of repository stored elsewhere, usually on a server 

## Part 2 - Link to the **Reference** repository
- Specify another remote repository named reference, this new remote is where you will fetch the Solutions and Exercises of the TPs
  ```bash
  $ git remote add reference https://github.com/EPFL-MICRO-315/TPs-Student
  ```
- Verify the new remotes
  ```bash
  $ git remote -v
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (fetch)
  origin        https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2 (push)
  reference     https://github.com/EPFL-MICRO-315/TPs-Student (fetch)
  reference     https://github.com/EPFL-MICRO-315/TPs-Student (push)
  ```
- Checkout to TP1_Exercise branch
  ```bash
  $ git checkout TP1_Exercise
  Switched to a new branch 'TP1_Exercise'
  branch 'TP1_Exercise' set up to track 'reference/TP1_Exercise'.
  ````
- and push the changes (new `TP1_Exercise` branch, tracking `reference` repo for the moment) to your repo (`origin`), specifying that the changes must track `origin` now (`-u`)
  ```bash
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
- As a final check, you can verify that:

  1) The list of branches

  ```bash
    $ git branch --all
    * TP1_Exercise
      main
      remotes/origin/HEAD -> origin/main
      remotes/origin/TP1_Exercise
      remotes/origin/main
      remotes/reference/TP1_Exercise
      remotes/reference/main
  ```
  - allows to see that :
  > -  There are well 2 branches (`main` and `TP1_Exercise`), `locally` and on the 2 remotes (`origin` and `reference`)
  > - The actual branch, indicated by the `*` before, is well `TP1_Exercise`

  2) The content of the git config of your project (except the core part):

  ```bash
  $ cat .git/config
    [core]
            .
            .
            .
    [remote "reference"]
            url = https://github.com/EPFL-MICRO-315/TPs-Student
            fetch = +refs/heads/*:refs/remotes/reference/*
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
  - tell you that the local branches `main` and `TP_Exercise` are well tracking `origin` remote "by default" and not the reference one. To do anything with `reference` (push/fetch/...) it will have to be specified 
  - This config file is one of the main git config files,
  - It is local to your copy of the repository, thus a clone of `https://github.com/EPFL-MICRO-315/tps-2023-group-name1-name2` won't contain the content .git/config
  - ⚠ That is why those steps must be performed on every computer to be used
  - This means you don't have to specify the remote when performing a `git push main` or `git push TP1_Exercise` 

# 💡 Further readings
- Congratulations, you have successfully set up your TPs' environment
- You can now go back to [TP1 - Part 5](https://github.com/EPFL-MICRO-315/TPs-Student/tree/TP1_Exercise#part-5---tutorial-for-programming-the-epuck2-robot)