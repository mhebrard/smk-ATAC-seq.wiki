## Install software
[GitHub](https://github.com/) or [GitLab](https://gitlab.com/) are online repositories that comes with handy tools for project management and especially version control.
* Create an account on [GitHub](https://github.com/) or [GitLab](https://gitlab.com/)
* Create a new repository from the Git* website

[GitKraken](https://www.gitkraken.com/) is a Git client. It ease the interactions with GitHub and GitLab
* Install GitKraken
* Connect GitKraken with the Git* repository
In ```Gitkraken / Preferences / Authentification```, Connect to your Git* account(s)
* Generate SSH Key
Click on ```Generate SSH Key and add it to ...```, that would register our machine to the Git* account and allow us to fetch, edit and push code. 
* Clone the repository
In Gitkraken, click on the folder icon on top left, then ```Clone```, select a Git* repository, a location then press ```Clone```

[Visual Studio Code](https://code.visualstudio.com/) is a text editor that become handy to develop modern applications
* Install Code
* Install extensions
In menu `View / Extensions`, search for "Material Icon Theme" and install. Click on "reload" button in the extension lists, then "activate" in the popup.
* Open your project
in menu `File / Open Folder` select your Git* project location
* Open terminal
in menu `View / Terminal`

## Get example data 
* navigate to the working directory (our Git* project)
* download snakemake tutorial project
```
wget https://bitbucket.org/snakemake/snakemake-tutorial/get/v5.2.3.tar.bz2
tar -xf v5.2.3.tar.bz2 --strip 1
rm v5.2.3.tar.bz2
rm environment.yaml
```
* create project structure
```
touch Snakefile
mkdir configs
mkdir envs
mkdir rules
mkdir scripts
```

Next: [First workflow](First)