### How are Assignments delivered?

Each assignment will be delivered as a directory in this repo (not the wiki) that contains a `README.md` file; for example, [the pre-class assignment: 00 -- Brace Yourself](../00--Brace-Yourself/README.md). This file will contain all the instructions for the assignment, a list of the minimal requirements and some "level-up" goals when you complete the minimums. If your work doesn't match these requirements, it will be rejected. Over time, the assignments will provide fewer and fewer explicit instructions, expecting you to fill in the details.

### When is my Assignment due?

Assignments are typically due at 12:30am on the morning of the next class day. Note that class runs Monday-Thursday, so while an assignment given Tuesday is due 12:30am Wednesday, an assignment given Thursday is due at 12:30am the following Monday. The reason for a midnight due date is to prevent you from staying up to all hours of the morning trying to complete your work. Any one homework assignment is not as important as you being fresh and ready for the next lecture topics. Keep that in mind as you progress through the cohort.

Many of the assignments will seem larger than you can complete in the time allotted. Part of your job will be to analyze the assignment, prioritize sections, and apply time constraints to your work to ensure that you complete _some_ of _every part_ of each assignment. _Always turn in what you have._

### How should I turn in my Assignment?

These are the bare minimal instructions you should follow for every assignment. Additional instructions or direction may be provided in the assignment file, but always ensure that you follow these steps:

* [Create a **Work In Progress (WIP) Issue**](https://help.github.com/articles/creating-an-issue/) in the class repository for every assignment
    * Name it according to the assignment name with your name appended, e.g. `00 -- Brace Yourself -- David Rogers`
    * Copy and paste the task list (i.e. check boxes) provided in the assignment file as the _description_ of your WIP Issue
    * Fill in more details! You will be expected to break down larger tasks into smaller ones; if you're daunted by a large task, break it down!
    * Estimate the complexity, difficulty, and risk of each _major_ piece of the assignment with T-shirt sizes: Small (S), Medium (M), Large (L), Extra Large (XL)
* _Check off tasks as you finish to demonstrate progress_; note the progress bar in [the Issues list](../issues)
* Create a new *Work In Progress (WIP) Branch* for the assignment in each repository that you'll be working
    * _Name the branch per the instructions in the assignment!_
    * Ensure that you commit _all_ your work into your *WIP Branch* _only_
    * Push that branch to Github _regularly_ to show progress; _don't wait until you're "done" to push your work!_
* Open a Pull Request (PR) to show your work:
    * Your _from_ or `HEAD` branch should _always_ be the *WIP Branch*; each assignment will specify a _into_ or `BASE` branch for the PR.
    * [Add a link to your **WIP Issue**](https://help.github.com/articles/writing-on-github/#references) in a comment on your Pull Request
    * Note that the PR will update automatically as you push more work to the branch
    * Do this step _as soon as you have a commit_; don't wait until the due date!

Some assignments will be long-running and will span several branches or Pull Requests (PRs). You may also be assigned groups or pairs for certain assignments. The assignment will dictate whether you both need code and branches in your own repos or if you're expected to share repositories for a project. You should _always_ create a *WIP Issue* in the class repo, though, and link to your work.

### How will assignments be graded?

Your assignments will be graded on a simple scale, represented by [Labels](../labels) on your *WIP Issue*. If the work provided:

* Does not contain links to your work in the various repos, does not match the requirements or contain the deliverables enumerated, your *WIP Issue* will be marked with the RED label.
* Just meets the base requirements but demonstrates a lack of effort or understanding:
  * Your *WIP Issue* will be marked with the ORANGE label
  * Feedback for improvement or further study or practice will be provided
* Meets or exceeds the requirements and demonstrates understanding of key concepts:
  * Your *WIP Issue* will be marked with the green label
  * Feedback for continued improvement _may_ be provided on the linked PR
* Demonstrates an exemplary effort worthy of additional recognition, it will be assigned a YELLOW label.

In any case, your *WIP Issue* will be reassigned to _you_ to review and close. If you don't review and close your Issue in a timely fashion, we'll start bugging you. If you have further questions about the feedback provided, please ask _in a comment_ and bring it to our attention. If you write us directly via chat, email, Twitter or otherwise, we will redirect you to the appropriate issue. This is for our protection as well as yours, to keep our conversations on-the-record.

### How do I know if I'm cheating or just collaborating with others?

You are expected to justify your own work. Even in pair- or team-based projects, you should be able to understand and explain any piece of code used by you in your project. If you utilize code from another source, you take ownership of the maintenance and continued development of it. If you do use code from another source, be sure to attribute in a comment where it came from and who authored it. Therefore, _exercise caution_ when playing "copy-paste-tweak" and _always attribute your source_.

[Plagiarism](http://www.plagiarism.org/plagiarism-101/what-is-plagiarism/) -- "the practice of taking someone else's work or ideas and passing them off as one's own" -- is forbidden. The wholesale copying of source code and passing it off as your own work will only hurt your longterm success as a programmer and will be met with severe consequences in the class such as forfeiture of Demo Day privileges and job placement assistance or even expulsion from the cohort.a
