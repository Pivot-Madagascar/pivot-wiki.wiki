<img src="https://imgs.xkcd.com/comics/git_2x.png" width="200" align="left" hspace="15" vspace="5">

We encourage everyone to use github to track and backup their projects. This is to ensure that code stays within Pivot and that code and data can be re-used and built upon internally. This page is intended to a quick guide to the bare minimum of using github for a Pivot project. If you are more familiar with github, you are welcome to use more advanced features such as branches, issue trackers, and merge requests. These instructions assume you are accessing git functions via RStudio, already have a github account, and are starting a new project.

Jenny Bryan's [`happy git with r` course](https://happygitwithr.com/) is an excellent resource to use throughout the process.

<br clear="left">

# Create a new repository

## On github

Each research project should have its own github repository, or "repo". This will correspond to a folder that contains everything needed to work on your project. It often is the same as the project directory for your R Project. Best practices for reproducible research include using an organizational folder structure that encourages using code to clean and analyze data and present results, so that it can be easily redone if a small change is made. See our [Folder Structure page]()for more info. We have provided a template github repo that will automatically create a repo with this folder structure.

1. Go to [https://github.com/Pivot-Madagascar/research-template](https://github.com/Pivot-Madagascar/research-template)
2. Click `Use this template` in the upper right corner
3. Name your repository with a short descriptive name. If it is part of a larger project we recommend using the project name first (e.g. `pridec-docker`). The name should not include spaces. This name cannot be changed later, so choose widely.
4. Provide a short description (this can be changed later).
5. Click `Create repository`.

You now have a repository for your project on the Pivot organizational github. You can edit the `README.md` file with your projects own information by clicking on the pencil symbol above the text. 

## Clone the repo to your local machine

In order to access this repo and its files on your computer, you need to clone, or copy it, to your computer. This can be done via RStudio.

1. In RStudio, go to File>New Project.
2. Select `Version Control>Git`.
3. Fill in the URL of your repo you created above, the project directory name (this should by default be the same as your repo name), and what folder you want to create this repo in.
4. Click `Create Project`.

This will copy the repo to your local machine. RStudio should restart and you can see the folders under the `Files` window. You can now start working on your project. Remember all files that your project needs should be within this project folder.

# Pushing (backing up) your changes to github

After you have worked on your project a bit, you will want to back up this work to github, a process that involves a "commit" and "push". This will create a snapshot of your code and data at this time and save it in the cloud, in case you need to come back to it. We recommend doing this anytime you have finished a concrete task (i.e. writing a script, moving raw data to the project, etc.), but at least once a month.

1. Open the `Git` window in RStudio. It will list all the files with changes. A file with a `?` is a new file, while a file with `M` is modified.
2. Open the window to Review Changes by clicking on the Checkbox icon.
3. Check the "Staged" boxes next to the files that you want to include in the backup. Ensure this doesn't include any private data files, such as individual IHOPE data, or `.Rprofile` files. You can also use a `.gitignore` file to make sure these files are not included by default. The template `.gitignore` includes information on how to do this.
4. Type a commit message in the box to the right. This message should describe the changes that you are saving to github. Some examples are: "clean environmental data", "explore data", "revise linear regression".  Below the first line of the message, you can include more detail about the changes, if you'd like.
5. Click the `Commit` button under the textbox. A window should pop up saying the changes you made, which have now been saved to the local git version control. If there was an error, it will be shown here. You can close this window once done.
6. In order to save these changes to github in the cloud, you must push them to your remote repo (the one on github.com). In the Review Changes window, click the Push button (with the green arrow). Another window will pop up, showing that the changes were pushed to your repo's url on github.com.

You can now go to your repo's URL and see that the recent changes to code and data have been saved. Repeat these steps of "committing" and "pushing" your project as needed.

# Data protection

We **NEVER** put any private data on github. The most common source of private data is the IHOPE surveys, which can only be shared as cluster-level means.

When pushing your changes to github, always double check that any files you are choosing to commit are ones that can be shared.

You can also use the `.gitignore` file to list any files that should not be pushed to github. By default, we have included several files that often include private information or keys. You can add other files that should not be included by listing their file paths relative to the project directory (i.e `data/raw/ihope-surveys.RData`).

It is recommended that you make a note in your `data/metadata.md` file what datasets are not being pushed to github and how someone in the future might access them, for example by emailing the Population Health Manager. This will allow a future user to get access to that data and successfully run your code that relies on it.

# Common troubleshooting

[TODO]: add common errors here