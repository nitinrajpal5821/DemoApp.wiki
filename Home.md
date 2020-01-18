# Welcome to the DemoApp wiki!
GitHub features:
code.code.code
pull requests
issues and project management
Documentation
notifications
Teams(RBAC)
Gists, Integrations
![Follow on Instagram](https://github.com/nitinrajpal5821/DemoApp/blob/master/_nitin_rajpal_nametag.png)
GitHub: working directory, staging, git repo and GitHub repo

config file change:
1. git config --global user.name "nitinrajpal5821"
2. git config --edit --global -- to edit global file
3. git config core.editor "notepad++ -multiInst -nosession"- make notepad++ default app for setting

4. commands:
	$ git
	$ git config
	$ git init "name": create repository
	$ git clone: clone to local and create remote 	tracking command
	$ git add : add file in staging area
	$ git commit: to commit changes in local repository
	ls -la to see files in particulor folder
	$ git remote add origin URL
	$ git remote -v : to check the connected remote references
	$ git push -u origin master: move changes local to remote and -u to create tracking relation btw locally and remote MASTER branch.
	$ ssh-keygen -t rsa -b 4096 -C "nitinrajpal5821@gmail.com": to generate ssh keys
	$ ssh -T git@github.com: add RSA host key for your laptop to list of known device 
	
	$ git branch branch_name: create new branch locally
 	$ git checkout -b "name": create new branch locally and switch me to new branch
	$ git push –u origin master
Update changes to git local repo procedure:	
git status
git add filename or . to add all in staging area
git status will show files waiting for commit
git commit -m "add comment"
git fetch: download all the changes from remote and add in local git database and will not merge we have to do that manually
git pull: will perform fetch and merge for us
git tag: to check if there is any tag in repository
git tag name master: add name tag in master branch
git log --oneline --graph --decorate –all: give details of history of all things done in repository
$ git tag -a v.01 -m "0.1 release" d1e1054: annotated tags , add messages, specofes release date with commit ID

Git push –tags: to add tags in remote github

Git tag –d name: to delete tag from repository

Git push origin :v.02: push tag v.02 to remote



Special files in a project:
README.md: rendored by github on landing page(markdown html like page using #)
LICENSE.md
contributing and contributor
changelog
support.md
code_of_conduct

create repository
add files locally
add in staging 
commit changes
add in the remote
now, add changes in github repository
and do changes locally’
try to push from locally will give error
pull first changes locally and then push changes to cloud
 

Pull = Fetch + Merge
Adding branch locally and pushing in remote:
Git checkout –b “branch_name”
Git add .
Git commit –m “new branch added”
Git push –u origin branch_name: -u will make that tracking relationship
 
Tags and release from web interface:
Release with release options and download option. Has option to attach binary files also which is not available for tags.

Fork:
 

GIST: gist is site projects from github allows users to share coce snippets and files , same like github repository based and public or secret. 


