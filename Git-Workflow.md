# Overview

As we've discussed so far the general flow of our git workflow will be as follows. 

- A sprint branch will be created for each sprint that is brached off of the master branch. 
- A story branch will be created for each story that is being worked on during a sprint. 
- Story branches will be merged into the sprint branch after a code review by means of a pull request on github.
- At the end of a sprint the sprint branch will be merged into master. 

That flow is fairly intuitive and easy to follow but just to be safe here is a picture describing the bullets. TODO: because I don't know a good way to go about it.

The rest of this document is going to get into the nitty gritty details of how to follow this workflow and hopefully manage it with the fewest possible by hand merges. All of the examples in this guide are commands that should not give you any errors or warnings. If you run something and get an error or warning seek help from a friend. 

# Nitty Gritty

The trick to being successful with this workflow is comfort with branches and the remote. This means understanding how to:
- Create a branch locally and remotely 
- Update a branch locally and remotely 
- Make a pull request through github's website

Once you have mastered these three things you will be ready to take on our agile workflow. 

## Creating Branches

Imagine that we've just finished our start up sprint meeting or whatever it's called. You know that during the meeting we made a sprint branch and you're ready to start coding away at your story. Where do you start? 

The first thing you're going to want to do so that you can start working on your story in a safe manner is to create a new story branch. (This assumes that you have cloned the repo locally. If you haven't then you should do that first.) Now it is very important that you create the story branch in the correct way. All story branches should be branched off the sprint branch. To accomplish this, we will want to change to the sprint branch and make sure that our version of the sprint branch is up to date with the remote. This can be done with:

```
git checkout <SprintBranchName> 
git pull origin <SprintBranchName>
```

Now that we are on the sprint branch and our branch is up to date with the remote we can make our story branch. The easiest way to do this is: 

```
git checkout -b <StoryBranchName>
```

Now everything is awesome, you should be able to see all of the branches locally by running `git branch -a` but if you go to github you'll notice your branch isn't there. To get github to recognize your branch all you have to do is run: 

```
git push origin <StoryBranchName>
```

This might seem silly especially because you haven't made any commits yet but it is not a bad habit because it forces you to verify that you are starting your story development in a clean working state. 


## Update a branch locally and remotely

Now that you've set up your own story branch you're ready to rock and you can more or less just code and commit away on your story branch. Remember to specify both the remote and the branch whenever you push or pull. Pushes should always be `git push origin <StoryBranchName>` unless you've set your remote to be called something other than origin. (I prefer salmon)

One thing that may happen is that developer A is working on a story which can only be completed when a different story that developer B is working on finishes. If that happens in the same sprint, when developer B has his story merged into the sprint branch developer A can update his local branch with the updated sprint branch. 

```
git pull origin <SprintBranchName> #Messy and dangerous. Only do when we have to
```

This is probably something that's both unpleasant and unavoidable. We can figure out the best way to handle these situations when they arise. 


## Github pull requests

These are pretty much the lifeblood of our workflow. I could make a huge section here filled with pictures and buttons that can be clicked but you guys will have better luck just playing around with it yourself. There are some gotcha's that I think I've already found and I'm sure there will be more as we go along. For now be sure:

- When submitting a pull request, make sure the request is to merge your story branch into the current sprint branch.  
- Never ever ever make a pull request to merge into master. We will merge all sprint branches together. 


# Big Takeaways

In short:
 - Make your own story branch that only you work on based off the sprint branch, not master. 
 - Use pull requests to perform code review and merging your story branch into the sprint branch.
 - If you're lost or confused just ask someone for help.   

 
