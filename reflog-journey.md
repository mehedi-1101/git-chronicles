For reflog practice, I have actually created a branch name `test-delete-branch`. I initally kept all the history actaully. I thought I would copy paste them later, but after running, `git reflog`, inside terminal, it get much longer than I have expected and the previos command history are gone now. But I will continue form here keeping everything recored. 

This one is after creating the branch: 

`76497f4 (HEAD -> test-delete-branch) test commit for reflog practice`

I initially copied the head hash from here. But it can be found later on from git reflog too 

Then I deleted the branch by running: 

`git branch -D test-delete-branch`

Then I ran `git reflog` to find the commit hash, which is `76497f4` in this case. 

You can see in the image below, 7th line is the commited line for deleted branch. I can copy the hash from there too. 


![Finding has by reflog](image.png)


Then I run the command to create a new branch from that hash:

`checkout -b recoverd-branch 76497f4`

Here in image, it shown the branch has been restored with previous commit also. 

![Restoring the branch](image-4.png)

It also resotre the file `reflog-journey.txt`.  Now for deleting and restoring just commit, I will use this journey file. As it is an important file for now. I will first commit it then delete the commit. 

It has last two commit and current head is at `cb26ed5`. 
![alt text](image-1.png) 

I have deleted the last commit by running `git reset --hard HEAD~1`. We can see the head got changed. Head is now at` 76497f4`. The commit is also gone. 

![alt text](image.png)


Also by running git status, I can see, reflog-journey became an untracked file. That's because I have been writting it continously in between the process. 
![Git status](image-2.png)

Now lets find the deleted commit in reflog and restoring that and create a new banch out of it. It is the 2nd commit in the picture

![alt text](image-3.png)



Then again I run the command for recover using that hash. `git checkout -b commit-recovered cb26ed5`

Now the commit is also restored and the file is back to the state before deletion.

![alt text](image-5.png)