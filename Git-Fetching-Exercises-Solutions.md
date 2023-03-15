# 🐈 Introduction
- We are going to see in this page how to fetch TPs Exercises and their Solutions from the reference repository
    - the labs solution will be released 1 week after you started working on the corresponding exercise
    - thus, you won't have a local of the solutions (neither of the exercises but the first one) when you first clone your repository during the week of the first lab
    - to do so, you will have to regularly fetch the reference repository https://github.com/MICRO-315/TPs-Student/ to download the Solutions or the new Exercises.


# ⚠ Pre-requist
- You must first be sure to have added the `remote reference` to your local repository
- Read the [wiki page to set up git for TPs](Git-Setting-up-git-for-TPs) if it's not done yet

# 👉 Steps to follow
- First, `Fetch From All Remotes` in order to recover all new available branches
  <p float="left">
      <img src="pictures/git/2.PNG" alt="drawing" width="900"/>
  </p>
- ⚠ BEFORE to checkout anything, you must have no **pending modifications** (stagged files or modified tracked files). Otherwise you must either `commit`, `discard` or `stash` them
  <p float="left">
    <img src="pictures/git/git_change_upstream/checkout.png" alt="drawing" width="900"/>
    <img src="pictures/git/git_change_upstream/checkoutbranch.png" alt="drawing" width="900"/>
  </p>
- Checkout to the new branch that you would like have locally, here that is `TP2_Exercise`
- ⚠ Add ***ASAP*** the new branch to your own `origin` remote repo: push that branch ***ONLY*** to `origin` remote with `upstream` enabled: 
  - Go to the git graph
    <p float="left">
      <img src="pictures/git/git_change_upstream/gitgraph.png" alt="drawing" width="900"/>
    </p>
  - You can see your new branch here, right-click on it and select `Push Branch...`
    <p float="left">
      <img src="pictures/git/git_change_upstream/push.png" alt="drawing" width="900"/>
    </p>
  - Confirm that the remote on which the branch will be pushed is the one of your group, `origin`; if it was the `reference` then unselect it and select your remote. Confirm that the check box `Set Upstream` is well checked in order that this local branch will track `origin` instead of `reference`:
    <p float="left">
      <img src="pictures/git/git_change_upstream/pushsetupstream.png" alt="drawing" width="900"/>
    </p>
  - Click on `Yes, push`
    <p float="left">
      <img src="pictures/git/git_change_upstream/pushverify.png" alt="drawing" width="900"/>
    </p>

This example shows the steps for TP2_Exercise but those will be the same for `TPx_Exercise`, `TPx_Solution` or any other branch that you can receive from `reference` repo.

# Compare your code with the solution
- In the Source Control tab, click on the `View Git Graph` button
  <p float="left">
    <img src="pictures/git/42.PNG" alt="drawing" width="900"/>
  </p>
- Holding `Ctrl` or `Cmd` key, select the 2 branches to be compared. You must select the commit title, at right of the branche's box.
    - e.g: **TP1_Solution** with **TP1_Exercise**
  <p float="left">
    <img src="pictures/git/5.PNG" alt="drawing" width="900"/>
  </p>
- A list of files that are different across the 2 commits have been generated
- You can now open and see the differences of any of these files just by clicking on it. 
- Below is what you might see when checking the differences in the **main.c** file and apparently the left panel contains the oldest version of the 2 files
  <p float="left">
    <img src="pictures/git/8.PNG" alt="drawing" width="900"/>
  </p>