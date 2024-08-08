# 🐈 Introduction
This page introduces how to fetch the lab exercises and their corresponding solutions from the reference repository on GitHub.
  - the lab solution will be released 1 week after you started working on the corresponding exercise.
  - thus, you won't have a local of the solutions (neither of the exercises but the first one) when you first clone your repository during the week of the introduction lab.
  - to acquire the new exercises and/or solutions, you will have to regularly fetch the reference repository https://github.com/MICRO-315/TPs-Student/ to download the solutions or the new exercises.


# ⚠ Pre-requisit
You must first be sure to have added the remote `reference` to your local repository. Click [here](Git-Setting-up-git-for-TPs) should it not be the case.

# 👉 Steps to follow
- First, `Fetch From All Remotes` in order to fetch all new available branches;
  <p float="left">
      <img src="pictures/git/2.PNG" alt="drawing" width="900"/>
  </p>
- ⚠ BEFORE checking out anywhere, you must have no **pending modifications** (neither staged nor unstaged). Otherwise you must either `commit`, `discard` or `stash` those modifications;
  <p float="left">
    <img src="pictures/git/git_change_upstream/checkout.png" alt="drawing" width="900"/>
    <img src="pictures/git/git_change_upstream/checkoutbranch.png" alt="drawing" width="900"/>
  </p>
- Checkout to the new branch that you would like have locally, here `TP2_Exercise` for the sake of illustration;
- ⚠ Add **ASAP** the new branch to your own `origin` remote repo: push that branch **ONLY** to `origin` remote with `upstream` enabled: 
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

This example shows the steps for TP2_Exercise but those will be the same for `TPx_Exercise`, `TPx_Solution` or any other branch that you can fetch from `reference` repo.

# Compare your code with the solution
- In the Source Control tab, click on the `View Git Graph` button;
  <p float="left">
    <img src="pictures/git/42.PNG" alt="drawing" width="900"/>
  </p>
- Holding `Ctrl` or `Cmd` key, select the 2 branches to be compared. You must select the commit title, on the right hand-side of the branch's box;
    - e.g: **TP1_Solution** with **TP1_Exercise**
  <p float="left">
    <img src="pictures/git/5.PNG" alt="drawing" width="900"/>
  </p>
- A list of files that are different across the 2 commits are generated;
- You can now open and see the differences between any of these files just by clicking on them;
- Below is what you might see when checking the differences in the **main.c** file, and apparently the left panel contains the oldest version of the 2 files.
  <p float="left">
    <img src="pictures/git/8.PNG" alt="drawing" width="900"/>
  </p>