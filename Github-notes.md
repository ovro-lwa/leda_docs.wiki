Git is a very powerful versioning tool, which when combined with the github web-based interface makes an excellent platform for collaborative development and documentation. It is, however, a little bit more complicated than SVN (which has, incidentally, [some support](#svn-support) through github). So, if you're unfamiliar, please read on.

## Adding documents to the repository

There are two methods:

1. Send the file to [Danny](mailto:dprice@cfa.harvard.edu) and get him to do it
2. Clone the leda_docs repo, add your file, then commit and push the changes.

## Cloning repository

To download the files, or to add new files to github, you first need to clone the repository (or "repo"). First, you'll need to install git, then open a command line, cd into the directory you want, and run:

     git clone https://github.com/ledatelescope/<repo_name>

where **repo_name** is [leda_docs](https://github.com/ledatelescope/leda_docs), [leda_server](https://github.com/ledatelescope/leda_server), [cuwarp](https://github.com/ledatelescope/cuwarp).

For a more in-depth intro, head over to the github help page, or the git guide:

* https://help.github.com/
* http://www.git-scm.com/book/en/v1/Getting-Started

A gentler introduction would be to use a graphical user interface for git:

* [Github for mac](https://mac.github.com/)
* [Github for windows](https://windows.github.com/)
* [Git for linux](http://stackoverflow.com/questions/1516720/git-gui-client-for-linux)

For Mac, I've (Danny) been using [Tower](http://www.git-tower.com/) as a GUI for managing git repos, and (Kaleidoscope)[http://www.kaleidoscopeapp.com/] and as a diff tool for merging conflicting files. Neither are free but you can get academic discounts if you ask.

## SVN support

SVN can be used to checkout sub-directories and single files without cloning the gihub repo.

     svn --username <ledatelescope> https://github.com/ledatelescope/leda_docs/trunk/

For more info, see the [official svn announcement](https://github.com/blog/626-announcing-svn-support).