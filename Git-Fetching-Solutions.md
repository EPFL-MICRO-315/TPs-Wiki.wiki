# 🐈 Introduction
- the labs solution will be released 1 week after you started working on the corresponding exercise
- thus, you won't have a local of the solutions when you first clone your repository during the week of the first lab
- to do so, you will have to regularly fetch the reference repository https://github.com/MICRO-315/TPs-Student/ to download the Solutions

We are going to see in this page how to fetch TPs and their solutions from the reference repository.

# ⚠ Pre-requist
- You must first be sure to have added the remote reference to your local repository
- Click [here](Git-Setting-up-git-for-TPs) if it's not done yet

# 👉 Steps to follow
- First, fetch from all the remotes
  <p float="left">
      <img src="pictures/git/2.PNG" alt="drawing" width="900"/>
  </p>

- Checkout to the new branch (reference/TP2_Exercise or reference/TP1_Solution)
  <p float="left">
    <img src="pictures/git/git_change_upstream/checkout.png" alt="drawing" width="900"/>
    <img src="pictures/git/git_change_upstream/checkoutbranch.png" alt="drawing" width="900"/>
  </p>

- You then need to add that new branch to your own repo (remote origin). To do so you need to push that branch to origin : 
  - Go the git graph
    <p float="left">
      <img src="pictures/git/git_change_upstream/gitgraph.png" alt="drawing" width="900"/>
    </p>
  - You can see your new branch here, right-click on it and select 'push branch'
    <p float="left">
      <img src="pictures/git/git_change_upstream/push.png" alt="drawing" width="900"/>
    </p>
  - Select the remote to push the branch to as **origin** and tick **set upstream**:
    <p float="left">
      <img src="pictures/git/git_change_upstream/pushsetupstream.png" alt="drawing" width="900"/>
    </p>
  - You can now click 'Yes, push' and check that origin was added as a remote of your branch. Ticking set-upstream made it the main one, so any modification you make from now on will be pushed to that branch !
    <p float="left">
      <img src="pictures/git/git_change_upstream/pushverify.png" alt="drawing" width="900"/>
    </p>

This example shows the steps for TP2_Exercise but those are the same for the solutions.


# Compare your code with the solution
- In the Source Control tab, click on the `View Git Graph` button
  <p float="left">
    <img src="pictures/git/42.PNG" alt="drawing" width="900"/>
  </p>
- Holding `Ctrl` or `Cmd` key, select the 2 branches to be compared
    - e.g: **TP1_Solution** with **TP1_Exercise**
  <p float="left">
    <img src="pictures/git/5.PNG" alt="drawing" width="900"/>
  </p>
- A list of files that are different across the 2 commits have been generated
- You can now open and see the differences of any of these files
- Below is what you might see when checking the differences in the **main.c** file
  <p float="left">
    <img src="pictures/git/8.PNG" alt="drawing" width="900"/>
  </p>