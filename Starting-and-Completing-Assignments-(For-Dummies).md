[This section will contain a broken-down, layman's terms version of the Assignments section of the Wiki. The point of this assignment is to teach myself how to properly set up and submit assignments.  I also need help becoming more organized, so perhaps there will be a section on that too (with JR Worley as a guest columnist). Expect humor along the way.]

Update (Sept. 13th, 2015)

###Starting and Completing Assignments For Dummies
The following is my understanding of how to start and submit assignments for this cohort. All italicized words come from the original wiki page on assignments. Please feel free to add/edit as you see fit. The aim in this is to help everyone understand the processes that will affect your success _even moreso than assignment completion._ Crazy, right? Read on.

Before we get started, do yourself a favor: 

Create a folder called ‘TIY-Assignments’ in Users/Yournamehere/
^That’s your home directory. 
Save all your assignments in this same place, for each one. This will save you sooooo much trouble when you’re trying to turn stuff in. 

_How should I turn in my Assignment?

These are the bare minimal instructions you should follow for every assignment. Additional instructions or direction may be provided in the assignment file [Read: the part the instructor puts in TIY-Durham/2015-FALL-FEE), but always ensure that you follow these steps:

 Work In Progress (WIP) Issue in the class repository for every assignment
Name it according to the assignment name with your name appended, e.g. 00 -- Brace Yourself -- David Rogers

Copy and paste the task list (i.e. check boxes) provided in the assignment file as the description of your WIP Issue 

Fill in more details! You will be expected to break down larger tasks into smaller ones; if you're daunted by a large task, break it down!_

Dave says, "Estimate the complexity, difficulty, and risk of each major piece of the assignment with T-shirt sizes: Small (S), Medium (M), Large (L), Extra Large (XL)”
Kelly says, “Go down the list from top to bottom”
I say, “Do the parts you need help from classmates with before you go home. Then fill in the other stuff while your begrudging/currently neglected significant other sleeps.”

Helpful Hint: Remember, this is all about learning how you learn and doing those things that will help you get the most out of it. You paid $12,000 and 3 months of your life for this. Never care what anyone thinks, when it comes to asking questions or needing help. You do you, boo. 

**Command line? ain’t nobody got time for that!”**
It’s actually not that scary. 
open the terminal. If you don't know where it is, click the looking glass thing in the top right and search for "terminal." Type the following, in separate commands:
cd users/yournamehere
cd tiy-assignments
pwd

This should show you everything in the current directory. Hopefully your stuff is showing up here, as it's being saved in tiy-assignments.  We'll see why in a moment. 


_Check off tasks as you finish to demonstrate progress; But make sure you’re cross-referencing it with the assignment instructions  on the TIY-Durham/2015-FALL-FEE repository. Sometimes, stuff looks crazy and is totally not matching up. Always good to double check. I recommend keeping a browser tab open with TIY-Durham/2015-FALL-FEE with the assignment instructions, and another one open with the yourgithubusername/TIY-Assignments/07—Your Name checklist.

Note the progress bar in the Issues list Here’s the fun part! You click on issues at the top of the page. You’ll see open issues you have. (Remember “issues” is the WIP Issue Dave mentions. This just means you clicked on TIY-Durham/2015-FALL-FEE and then the issues icon (little ! mark) and Created a new issue.) From Issues, you can see your progress on the assignments. These correspond to the checkboxes you’ve marked off.

Create a new Work In Progress (WIP) Branch for the assignment in each repository that you'll be working. Ok, so we’re always navigating to yourgithubusername/TIY-Assignments to create the branch. Creating a branch just means you click the button that says Branch:Master (this will expand it downward and give you a place to type your new repo). Then you type the new repo for the assignment, based on the name of the day’s assignment from TIY-Durham/2015-FALL-FEE_

Helpful Hint: Don’t change the file names. It’s equivalent to deleting things, as far as GitHub is concerned. Why? Because then Octocat can’t locate your file. 

Name the branch per the instructions in the assignment! They’ll always start with the number of the day (e.g. day four is 04), followed by a space, followed by two dashes, followed by another space, then your first and last name. 

_Ensure that you commit all your work into your WIP Branch only_

This means be very careful when doing things through the command line. Make sure you’ve specified where your file is in the terminal before doing that command line github magic.
So again, that’s

cd users/yournamehere
cd tiy-assignments

Assuming you’ve saved all your assignments in users/Yournamehere/TIY-Assignments, you can now hit `ls’ to list the contents of that directory. Do you see the file you want to push? Sweet. If not, make sure you’ve saved the changes and try again.

Once you’ve found it, you’ll type:
Git Status 

Git Add (with the filename you want to push to git)

Git Commit -m (with a message)

Git Push


_Push that branch to Github regularly to show progress; don't wait until you're "done" to push your work!_ True, y’all. GIT PUSH IT REAL GOOD!

Now, this is important: CHECK GITHUB TO MAKE SURE YOUR WORK SHOWs UP. Make sure it’s in the right place, too. Find that place, and paste the link as a comment on your Issue. This is called "covering your @$$.” It’s not a programming term persay, it’s just something my mom always says.  

_Open a Pull Request (PR) to show your work:
Your from or HEAD branch should always be the WIP Branch; each assignment will specify a into or BASE branch for the PR._

So once you’ve made a WIP Branch (07—this-assignment-here), hit the green button at the top of the screen and merge it with the master. This can be tricksy. Ask Shay for help.

_Add a link to your WIP Issue in a comment on your Pull Request_

Once you make that pull request, drop in the URL of your checklist issue thang. This helps people find your stuff, including you.

_Note that the PR will update automatically as you push more work to the branch
Do this step as soon as you have a commit; don't wait until the due date!_

In other words, just keep saving and git add/commit/pushing your work until you are absolutely certain it has gone through, for the version you’re currently on. 

Good luck, fellow student! :)