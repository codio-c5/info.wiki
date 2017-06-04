Feel free to edit this to provide information on how to collaborate on C5 content.

## Creating a brand new project
I suggest that this is done by Anne always, although it is not strictly necessary.

- Create a new project in Codio. I suggest you use the Python stack for the time being until we decide on a final stack. 
- Edit the new project if you like (not necessary). 
- When ready to link the Codio project to GitHub, go to https://github.com/codio-c5
- Create a repository in GH by pressing the **New** button.
- Give the new repo a name.
- On the next screen, press the **SSH** button
- Copy the link lower down that looks something like **git remote add origin git@github.com:codio-c5/test-project.git**
- Back in Codio, open a new terminal window from the **Tools->Terminal** window.
- Enter **git init** to initialise a repository on the Codio box.
- Paste in the copied link that looks something like **git remote add origin git@github.com:codio-c5/test-project.git** and press enter. A this point, the Codio Box is properly linked to the GitHub repo.
- On the command line, enter **git add -A**. This tracks all new files in the repo.
- then **git commit -am 'some useful text that summarises this commit**. This adds all changes in all tarcked files to the repo.
- Finally, enter **git push origin master --set-upstream**. This pushes the committed files to the GitHub repo.

You can now carry on working. Please refer to 

