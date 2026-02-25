### STREAM OF CONSCIOUSNESS - GIT CHRONICLES

This file tracks my journey completing the task and learning Git rebase, reflog, with advanced Git operations.

Rules to follow: Never delete, never edit previous entries, write as thoughts come.

---

My first thought was what to name the git repo. As I learned rebase and reflog kinda similar to time travel, its basically gives you the power of undo your own mistake from past. It is also relevant with keeping history intact. I choose chronicles, as it basically represent the record of anything historic and also it is relevan with terms like  `sequential account of events across timelines`. I am hoping I will also enhanced my md file writing skill through this, as I am writing this witough the help of any AI. 


Now, I have created the main branch and added task.txt in local with the description of the task. and analyzed it througly withe an AI just to understand and explore all the options.I have go through the provided slide of advance git. And also generated a git guide file that contains the commands and description(lcoal only file - I will use stash before commit for the local only files). 

And for this conciousness file, I will now commit it to the main. Then switching the brances, I will checkout main and update this file after each subtask or something worth commit will be added. I mean the flow will be **-> cheout other barnch - do something - keep writing the stream file as I go - then commit the task - checkout main - update the stream file - commit - switch again to other branch.**  

now first commiting the sream file and task.txt(this one is for me to keep task file here)


#### Task 1: PR branch 1
I thought adding headline like this commit by commit would help to maintain the flow fo this file. 

So far I just commited 2 files in main. Now as for `Task 1`, I need to `three` cascade PR with  minimum `two` commits each. I have just checkout new branch named pr1. I have done my first commit on pr1 branch. But got a little bit confused about one thing. Should I push to remote after each commit? or should I complete  till task 2 first then everyting push to remote? 

Naturally, I would push after each two commits to raise a pr, but lets experiments, I will push after complete everything. Afaik, git stores everything by commit. 


#### PR branch 2:
Now I have checkout the PR2 branch and will add two commits here also. Nothing much to do here. just created a pr2.txt file and commited with two different message. Now I will checkout main and update this file again to keep it as natural as possible with the flow. 

But I am facing one issue, I thought, I would just write this file along with every other branch then just checkout and as this file is locally edited, it will be in the new branch. But realize thats how it is not working. I can use stash also. But right now, I am just writing as I am going, and then copy them and paste them to main and then commit from here. 


#### PR branch 3:
Now I am one pr3 branch. one thing I am not sure, as I am not pushing anything remote till now, I am not sure will the commit history stays alrgith or I will messed it up at the end. Lets see. Lets just complete task 1 first.

I am done with the third branch also. now need to checkout main and update this file also. Then I will start second task. 


## TASK 2: Git rebase

Now I will continue on task 2. I need to navigate my pr1 branch and consolidate my six commits into three. but wait, My pr1 branch will have just 3 commit ig? including the main one? or idk. I am not sure about this. where can i find six commit here. 

## Damnn!

I totally misunderstood the task. I started the task after just reading task 1 and totally forgot about earlier session conversation also . Thats why I should always start task on time. Anyway, I did a mistake , I only create 2 commit per branch, but it needs `six` unique commits per branch. so in total 18 commits with three cascading branch. Though the written task was confusing actually, It seems like I just need to have 6 total commits, untill I go to task 2.  

Sooooooooo, what can I do now, lets see! 
lets got to banch by branch and create more commits to them. 

I have just completed all the 18 commits throughout the three branch. Added minimla line and same type commit message to each. Now we can move forward to task 2.


#### Taks 2 continue:

Now for task 2, I need to modify my commits. Need to go pr1 and then consolidate my `six` commits into `three`. then need to go pr2 and do the same but task says lastly fix my pr3 history. this part is not clear to me. which history needs to be fix? Lets explore! I mean lets do the first two. 

for this one, I need to run interactive rebase ig. I will follow what **Abir** Bhai taught me today about interactive rebase. `git rebase -i main` and then chooose which commit want to keep. Lets do this by switching the branch. 

I did run interactive rebase for the pr1 branch. It felts good actually. Changed one commit messge while squashing, kept rest of them as it was. also before squashing, I use `pick` and `squash` to choose which one to keep and which one to merger. I choose squash for 2,4,6. PR1 has now total 3 commit. 

Now, what I learn/see is pr2 which was branch off form pr1 , it has history conflict now? I am not sure if I am thinking correctly or not, but it seems like pr2 is currently based on the old pr1 and i need to update it to the new pr1 by simply rebasing it? Lets do that. will see what happen next. its not the end of the world. 


So, theres a lot... So, as pr2 has 6 commits too, i tried to rebase and squash that into 3. then got conflict. then i saw extra two commits were added there. so i drop them and pick+squash other. below is the lines: 

```bash
drop 920fa4b # added pr1.txt file for the sake of this commit :3
drop 9c94622 # updated the pr1.txt file with a new line for a new uniqe commit
pick ddeed68 # added pr2.txt with three line as first commit
squash 955fbee # updated pr2.txt with new lines for the unique second commit
pick 8bf70ec # third commit on pr2 branch
squash 10facd4 # fourth commit on pr2
pick 214f82c # fifth commit on pr2
squash f2c5289 # sixth commit on pr2. completed pr2 with 6 commits

```

Kinda feeling good that I am able to write a md file with some extent! Whatever, I drop two commits that were form old pr1. And I squash other 6 commits into 3. Interactive rebase it good - it also lets you edit any commit message if necessary when squashing. 

But But, some unwanted thing happend. IDK how or why. I need to find that out. pr2 got rebased onto main instead of pr1. I need to fix this now. But idk how, lets explore and come back here after fixing. 


Ohho! That was kinda easy. I explored and search for the fix actually. All I needed was just switching the pr2 branch 
and run the command `git rebase --onto feature/pr1 main`. what is does is , it takes pr2's commit and replays them on top of pr1 instead of main. woah. cool. it got fix by that one command. I need to futher explore this command later on. 



**Now, Task 2(3)**, I need to fix the pr3 history. 

I will run interacvie rebase and fix that again.  It felt hasslefree this time actually. I run interacive rebase then saw the commits. total four commits were there from pr1 & pr2. i drop them and squashed them. 

```bash
drop 920fa4b # added pr1.txt file for the sake of this commit :3
drop 9c94622 # updated the pr1.txt file with a new line for a new uniqe commit
drop ddeed68 # added pr2.txt with three line as first commit
drop 955fbee # updated pr2.txt with new lines for the unique second commit
pick 976a1d4 # adding pr3.txt for thrid branch
squash 3e88059 # update newlines for second commit of thrid branch.
pick 8931787 # third commit on pr3 branch
squash 6524bd3 # fourth commit on pr3
pick fccc606 # fifth commit on pr3
squash d92f1ab # sixth commit on pr3. completed pr3 with 6 commits. task 1 done
```

Ohho, I might not need to use squash for this branch. Because We were just supposed to fix the history of this branch. not reducing the commits. but its okay ig. what can go wrong. Also commits graphs now looks kinda what I expected and its good. 

```bash
 git log --oneline --graph

* d83f7f3 (HEAD -> feature/pr3) fifth + sixth commit on pr3 after rebase.
* c4091db third and fourth commit(squashed) on pr3 branch
* 2bed375 adding pr3.txt for thrid branch later added newlines.
* 7dbc091 (feature/pr2) fifth and sixth commit on pr2. now squased into total three.
* 91a7dc0 third & fourth commit on pr2 branch
* 01128ef added pr2.txt with three line then updated it with 2nd commit.
* 18748ac (feature/pr1) fifth commit on pr1 branch
* b894990 adding third and fourth commit combined by squashing to pr1
* eea47d7 added pr1.txt file for the sake of this commit :3
* 4d1bbcb added 4 more commits to each branch for task 1 completion
* b5bce7f task2 got delayed because of misinterpretaion of task 1
* a501adc update stream file after completing task1.
* 712b399 done with pr2 branch with some confusion
* 72549ff stream: completed pr1 branch with 2 commits
* 0b29c9e (origin/main, origin/HEAD) added two files. stream file and task file
* 517224e Initial commit
```

So, I think I am done with task 2 now. Lets go ahead for task 3 after commiting this. I also should push everything remote by now. 


One thing, I forget to mention, For pr2, I faced an issue that it got rebased on main. Now I understand, It actually depends on the commands. for pr3 I ran, `git rebase -i feature/pr2` - so it got rebased on pr2. I blindly ran main on pr2 commands. Thats why it happend. 

Another thing, Should i push everything to remote now or should I continue to complete task 3? I am leaning towards to pushing first actually. But lets just do the opposite. complete the task 3 first then push everything at once. Its just an experiments. As my old habbit is pushing after every commit. 

So for task 3, i planned to create a new branch for reflog practice. Because I dont wanna mess up the existing three branch. lets start that. 

That was a loads of works actually. I have completed the task 3. As i maintained another documentaion for task 3, I am writing in short here. I just delete a branch. a commits, then restore them using their head. Keeping track of heads is very crucial for this actually. I have added detailed reflog journey inside that file. S0, keeping it short, SO far task 3 is complete