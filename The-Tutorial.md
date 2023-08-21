## Setting Up Git and VS Code for GitHub: A Step-by-Step Guide


***Check for Existing Git Installation:***

- Open your command-line interface (Terminal, Command Prompt, etc.).

    Type `git --version` and press Enter.

    If Git is already installed, you'll see its version number.\
    If not, you'll receive an error message.

- Install Git:

    *If Git is not installed, follow these steps:*

    1.	Download the Git installer for your operating system from the official Git website: https://git-scm.com/downloads
    2.	Run the installer and follow the on-screen instructions.
    3. Once installed, repeat the `git --version` command to verify the installation.

***Setting Up GitHub Account:***

If you don't have a GitHub account, sign up at https://github.com.\
Verify your email address by following the link sent to your email.

- Configuring Git:

    1. Open your command-line interface.
    2. Configure your name and email for Git using these commands:

        `git config --global user.name "Your Name"`\
        `git config --global user.email "youremail@example.com"`

***Setting Up VS Code:***

1. Download and install Visual Studio Code from the official website: https://code.visualstudio.com/download
2. Launch VS Code after installation.

- Connecting to Company GitHub and Cloning a Repository:

    1. Open your browser and navigate to your organization's GitHub repository.
    2. Click on the "Code" button and copy the repository's URL.

- Cloning the Repository Using VS Code:

    1.	Open VS Code.
    2.	Open your Terminal.\
        Navigate to the directory where you want to clone the repository using\
        the cd command (e.g., `cd Documents`).
    3.	Copy the repository's URL from GitHub.

- Clone the Repository:

    In the command prompt, use the `git clone` command followed by the repository URL and the desired folder name:

    `git clone <repository-url> <folder-name>`

    Replace <repository-url> with the copied URL and <folder-name> with the name you want for the local repository directory.

- Open VS Code from Command Prompt:

    With the cloned repository folder as your current working directory, open Visual Studio Code from the command prompt using:

    `code .`

    This command opens VS Code with the current directory as the workspace.


**Now you've successfully cloned the repository using the command prompt and opened it in VS Code for further work.**


***Making Changes and Pushing to GitHub:***

1.	Make changes to files in your local repository.
2.	Save the changes in VS Code.
3.	Go to the Source Control panel (branch icon) in VS Code.
4.	Review the changes, add a commit message, and click the checkmark icon to commit the changes.
5.	Click on the "..." (three dots) menu and select "Push" to push the changes to the GitHub repository.

**If everything goes according to plan you should now have a fully functioning, cloned workspace repository in Vs code.**

