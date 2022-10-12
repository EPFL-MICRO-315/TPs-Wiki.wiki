# 🐈 Introduction
- To be the most effective, it's essential to use correctly the tool Git
- In fact, Git is a tool great for both versioning and working in teams
- Git is such a versatile tool that there is never only one way to do it
- There are however things you should not do and things we recommend you do

# 💡 Recommendation for the TPs
- do not create more branches than the set 
  - main
  - TP1_Exercise
  - TP1_Solution
  - TP2_Exercise
  - TP2_Solution
  - ...
- You and your teammate should be working in the same branch (e.g: TP1_Exercise)
- If both of you have edited files in the same time on your own computer, then you might run into conflicts
- To resolve those conflicts, one must simply merge the 2 version

## Example
In a purely hypothetical context, suppose that:
- the student1 modifies the file main.c and then push the changes to the repository
- the student2 modifies the file main.c and then try to push the changes to the repository BUT he forgot to pull the changes student2 made
- student2's push trial will not succeed because of conflicts, in fact the file main.c was modified both student at the same time
- on student1's computer, VSCode will ask to merge the 2 branches
  <p float="left">
      <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/git/20.PNG" alt="drawing" width="800"/>
  </p>
- you can click `Open merge editor` to be in a more user friendly UI
  <p float="left">
      <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/git/21.PNG" alt="drawing" width="800"/>
  </p>
- in the areas `1` and `2` you can select which changes, line by line that will appear in the merged branch
- it is also possible to make further changes in the area `3`
- When you think the merge is complete, click on `Accept Merge` and then commit it
  <p float="left">
      <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/git/22.PNG" alt="drawing" width="800"/>
  </p>

# 💡 Recommendation for the mini-projet
- Supposing your group have dispatched the work among student1 and student2 by tasks
- It makes sense in this case to create a ranch for student1 and another for student2 respectively named `student1` and `student2`
- There would still be a main branch named `main`
- Once student1 is happy with his version, he can do a merge with the branch `student1` once in the branch `main`:
  ```bash
  $ git checkout main
  $ git merge student1
  ```