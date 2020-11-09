Research topics or learning tasks will be explained under this title.

Git is one of the most popular version control systems.
There are two types centralized , distributed
Git is distributed which you can take a local copy of the project
Github is the service that hosts git projects. To use git you dont have to work with github.
VCS -  VERSİON CONTROL SYSTEM İS THE SAME AS SCM SOuRCE CODE MANAGER
commit is a snaphot of the project.
Repo or repository consists of commits
working directory – staging index – repository
you move the files to be committed to staging index from wd. Then when you commit them they are moved to the repository
git knows what file is new or changed.
When a commit is made only the changes that are in staging index are saved.
When a commit is made git creates an id for it which is a SHA secure has algorithm



Heads up! We'll be using the following terminal commands in this lesson:
    • ls - used to list files and directories
    • mkdir - used to create a new directory
    • cd - used to change directories
    • rm - used to remove files and directories
We'll also be using the idea of the current working directory, the directory that your shell is "looking at" right now. Using cd changes your working directory, and using ls (by itself) lists the files in the working directory. If you lose track of what your shell's working directory is, you can print its name with the pwd command (which stands for "print working directory").

git clone https://github.com/udacity/course-git-blog-project
if you want to give another name to the target directory
$ git clone https://github.com/libgit2/libgit2 mylibgit
$ git clone <path-to-repository-to-clone>
…or create a new repository on the command line
echo "# deneme" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/melikemaranki/deneme.git
git push -u origin main
                git 
…or push an existing repository from the command line
git remote add origin https://github.com/melikemaranki/deneme.git
git branch -M main
git push -u origin main
…or import code from another repository


git log shows info about existing commits
git show displays info about given commit

colon at the end of the log means there are more lines to displays
to scroll down, press
        ◦ j or ↓ to move down one line at a time
        ◦ d to move by half the page screen
        ◦ f to move by a whole page screen
    • to scroll up, press
        ◦ k or ↑ to move _up_ one line at a time
        ◦ u to move by half the page screen
        ◦ b to move by a whole page screen
    • press q to quit out of the log (returns to the regular command prompt)
page up page downso we don't really need to see the entire SHA. We could get by perfectly fine with knowing just the first 6-8 characters. Wouldn't it be great if we could save some space and show just the first 5 or so characters of the SHA?
git log --oneline
The git log command has a flag that can be used to alter how it displays the repository's information. That flag is --oneline:
git log --stat
Stat flag abr for statistics shows number of line insertions and deletions namely statistic in a commit
The git log command has a flag that can be used to display the actual changes made to a file. The flag is --patch which can be shortened to just -p:
git shows changes by line so if a line is change its first version shown as deleted in red new version is shown as added green.
That's right! git log -p -w will show the patch information, but will not highlight lines where only whitespace changes have occurred.
git log
    • git log --oneline
    • git log --stat
    • git log -p

But did you know, you can supply the SHA of a commit as the final argument for all of these commands? For example:
$ git log -p fdf5493
By supplying a SHA, the git log -p command will start at that commit
Keep in mind that it will also show all of the commits that were made prior to the supplied SHA.
The other command that shows a specific commit is git show:
However, git show can be combined with most of the other flags we've looked at:
    • --stat - to show the how many files were changed and the number of lines that were added/removed
    • -p or --patch - this the default, but if --stat is used, the patch won't display, so pass -p to add it again
    • -w - to ignore changes to whitespace


Let's do a quick review of what's going on and what we're about to do:
    • we have some new files that we want Git to start tracking
    • for Git to track a file, it needs to be committed to the repository
    • for a file to be committed, it needs to be in the Staging Index
    • the git add command is used to move files from the Working Directory to the Staging Index
    • there are currently three, untracked files in the Working Directory
      index.html
        ◦ app.css in the css directory
        ◦ app.js in the js directory
So the first step to getting any files committed to the repository is to add them from the Working Directory to the Staging Index. We will be using the git add command to move all three of these files to the Staging Index.
The Period .
The period refers to the current directory and can be used as a shortcut to refer to all files and directories (including all nested files and directories!).
$ git add css/app.css js/app.js
# would become
$ git add .
The git add command is used to move files from the Working Directory to the Staging Index.
$ git add <file1> <file2> … <fileN>
Bypass The Editor With The -m Flag
TIP: If the commit message you're writing is short and you don't want to wait for your code editor to open up to type it out, you can pass your message directly on the command line with the -m flag:
$ git commit -m "Initial commit"
The git diff command can be used to see changes that have been made but haven't been committed, yet.
Globbing lets you use special characters to match patterns/characters. In the .gitignore file, you can use the following:
    • blank lines can be used for spacing
    • # - marks line as a comment
    • * - matches 0 or more characters
    • ? - matches 1 character
    • [abc] - matches a, b, _or_ c
    • ** - matches nested directories - a/**/z matches
        ◦ a/z
        ◦ a/b/z
        ◦ a/b/c/z
So if all of the 50 images are JPEG images in the "samples" folder, we could add the following line to .gitignore to have Git ignore all 50 images.

Reference: https://www.udacity.com/course/version-control-with-git--ud123
