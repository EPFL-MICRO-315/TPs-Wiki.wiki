## End of mini project

Normally, you have your repository locally on your computer, but not necessarily updated if your partner has pushed changes since. In addition, you may not have synced up with the changes we might have made on the `reference` remote.

>[!WARNING]
>At the end of the mini-project, you have to think about saving up your work because you will be removed from the EPFL-MICO-315 organisation and your `origin` repository `https://github.com/EPFL-MICRO-315/tps-2024-group-name1-name2.git` **will be deleted anytime after July**. Indeed, this repository cleaning is undertaken yearly to avoid overloading the organisation with old projects.
>
>Moreover, once removed from the EPFL-MICRO-315 organisation, you will lose access to all private repositories, including:
>
>- [EPFL-Micro-315/TPs-Student](https://github.com/EPFL-MICRO-315/TPs-Student): your `reference` remote.
>- [EPFL-Micro-315/TPs-Student/Wiki](https://github.com/EPFL-MICRO-315/TPs-Student/wiki): the private part of the wiki for the course. You will then need to use the public wiki via https://github.com/EPFL-MICRO-315/TPs-Wiki/wiki.
>
>Note that if you forked any private repository from this organisation, the resulting fork will also be lost.

>[!IMPORTANT]
>If you want to sync up your work nicely or keep a trace of the labs for future reference, we encourage you to do a backup **before 30th June**. To do this, the following steps need to be taken:

- syncing your work with your `origin`. From your TPs folder:
```shell
git fetch origin
git pull origin
git push origin

```
- syncing the solutions and exercises from `reference`. From your TPs folder:
```shell
git fetch reference
git pull reference

```
- remove the link with the reference repository and rename the link with the origin repository, as both of them will be not anymore reachable. From your TPs folder:
```shell
git remote remove reference
git remote rename origin old_origin

```

- create a new `your_repository_name` GitHub repository on your profile (from github.com/your_username in a browser), and save your work there. Replace `your_username` and `your_repository_name`. From your TPs folder:

<div class="box"><pre>
git remote add origin https://github.com/your_username/your_repository_name.git 
</pre></div>

>[!IMPORTANT]
>Under Windows these next commands must be executed in the terminal inside VSCode for E-Puck2 in order to use the `bash` terminal

```shell
git remote remove old_origin
for branch in $(git branch --list | sed 's/\*//'); do
    git push --set-upstream origin $branch # Pushes each branch on your new remote and sets it as upstream
done

```

Feel free to ask for support if necessary by making an issue on this Github repository (`https://github.com/EPFL-MICRO-315/TPs-Wiki`) or shooting us an email.