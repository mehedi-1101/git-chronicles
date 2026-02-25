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