### Local Environment Setup

For Mac, you'll use the app Terminal. You can also download other terminal-type applications. I use one called iTerm.
For Windows, you'll use Command Prompt.

The first thing you'll need to do is to clone the repository. This will take everything contained in the repo on GitHub, and put it into your file system locally. It will also created a link between the two, so you can make changes and "push" them back up to GitHub, "pull" down other peoples' work, etc.

### Creating a Personal Access Token (PAT)

This is necessary to clone the repo, and push and pull code to and from there locally. When your terminal/command prompt asks for your username and password, you'll usually be entering in your GitHub email address as your username, and your PAT as your password. (GitHub doesn't accept your personal GitHub password anymore for repository usage, which is why we need to create this PAT).

* On GitHub, click your profile picture in the top-right of the page, and click on 'Settings'
* From the Settings page, looking at the list on the left side of the page, scroll down to the bottom, and click on 'Developer Settings'
* From the Developer Settings page, click on the bottom item on the left, 'Personal Access Tokens', and click 'Tokens (Classic)' from the dropdown that appears.
* From this page, near the top and on the right side of the page, click on the button called 'Generate new token', and click 'Generate new token (classic)' from the dropdown that appears.
* From this token-creation page, you'll give the token a name (doesn't matter really, you can call it "GitHub token")
* Give your new token a time frame (I pick up to 1 year, which I think is the limit).
* Under "Select scopes", click the checkbox for "repo" as a whole (so "repo", and everything indented within "repo" is checked)
* Also click the "project" scope at the bottom (so "project", and the indented "project:read" selection within it are both click")
* Click the green button "Generate token" at the bottom of the page to create your new PAT. Upon creation, it will give you your PAT. COPY IT AND SAVE IT SOMEWHERE. I usually just save it in a notes app, somewhere accessible. You'll need to use it when downloading and linking the GitHub repository, but will need to use it only rarely after that

* If you ever lose this PAT, everything is broken forever. JK. If you lose the PAT, or it's not working, just delete that PAT from the GitHub page that displays your current PATs, and then repeat the above steps to create a new PAT, and save that new one somewhere.

### Cloning the repo

* Navigate in your terminal/command prompt to the folder where you want the bio-map repo to be on your computer.
* In a browser, navigate to the repository on GitHub. From the repository's page, you'll see a green button near the top that says "Code". Click this.
* Within the options that pop up, make sure "https" is selected, and then copy the url (it should be: https://github.com/steveprograms/bio-map.git)
* Back in your terminal, assuming you're in the folder you want to clone the new repo to, input the following command:
`git clone <what you copied>` which should be -> `git clone https://github.com/steveprograms/bio-map.git`
* This will clone the repo into your folder. Once that's done, navigate into the root of the newly created bio-map repo
    * On Mac, this should be `cd bio-map`
    * On Windows, 

