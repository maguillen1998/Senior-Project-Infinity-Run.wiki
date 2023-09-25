# Creating a branch and distributing work
1. We should always create a new branch for any changes we wish to make.
2. Branches should be self contained, Ideally with all changes occurring in a single folder of the project.
3. When created new prefabs, always create a folder dedicated to that prefab to hold all relevant assets.
4. avoid making changes to any files that are not within the scope of your branch. for example, if you are working on the Level Generator, Do not mess with any of the PC's files or the Obstacle files, etc...
5. only make a pull request into main when the feature of the branch you are working on is complete. Main should always be Deployable



***
To start, branches should always represent features. For example, if you want to add the ability for a user to login you should probably create a branch called “user_authentication” and in that branch you should only update what you need to to enable a user to login.

It’s also important when collaborating that your team picks features that don’t have overlapping code. For example, you shouldn’t be working on a “user_login” branch at the same time that your teammate is working on a “user_logout” branch because the chances that you’re working on the same files and are writing overlapping code are very high.


***
[Useful Guide to Best GitHub Practices](https://medium.com/@jonathanmines/the-ultimate-github-collaboration-guide-df816e98fb67)