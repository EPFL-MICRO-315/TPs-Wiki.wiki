# 🐈 Introduction

Like any other project, the various repositories of EPFL-MICRO-315 are evolving and need to be updated continuously. This is espacially true as:
- TPs' descriptions naturally contain errors and it is important that this be corrected. Therefore, the README.md files of the TPs might be modified and published back in the repository `TPs-Student` (`reference` remote in your local `TPs` folder). 
If you follow the TP instructions by browsing the README.md file of the relevant branch on https://github.com/MICRO-315/TPs-Student, then the change will be automatically visible on the web page after a refresh of the page, similarly to Wiki pages. However, the files in your your local `TPs` folder and in your `TPs-2024-group-name1-name2` repository (`origin` remote) won’t be updated automatically.
- Sometimes the code given at the beginning of a TP may require some corrections (nothing is perfect ;-)). The corrected versions will be made available to everyone in the corresponding branch in `TPs-Student`. In this case, it is a little more complicated than simply pulling the changes, as you may have made some changes in the meantime, including at the same code lines as our corrections. 

In fact, all this is just the common situation in any code development and version management for which Git provides real help. It’s exactly the same problem that appears when at least two people work together and each person does their own work and then share the work through a common repository.

In both cases you should check regularly:
- On your `origin` remote if there have been any changes from your partner.
- Sometime if you are interested (or curious) or **when we ask you**, on the [`reference`](https://github.com/MICRO-315/TPs-Student) remote if there have been any changes to fetch.

In both cases, you should apply the right merge and it will be up to you to decide what you agree to take.

# ⚠ Pre-requisit

Ensure that the remote `reference` was added to your local repository. Check [Setting up git for TPs](Git-Setting-up-git-for-TPs) should it not be the case.

<p float="left">
  <img src="pictures/git/TPs-Student.png" alt="drawing" width="500"/>
</p>

# 👉 Fetch from all remotes
Get in the habit to often `fetch from all the remotes` in order to recover **all new available** branches ***with their updated position***, `branches being continuously updated !`

  <p float="left">
      <img src="pictures/git/2.PNG" alt="drawing" width="900"/>
  </p>

As already explained in [Fetching Exercises and Solutions](Git-Fetching-Exercises-Solutions), this operation, equivalent to the command `git fetch --all`, does not change the code of your Worspace, nor adds the new branches locally or on your repository. Instead, it allows you to see if any modification was done on any remote and if it is relevant to take it into account quickly. From `reference` remote it could be important if there are changes on the same branch you are working on locally.
