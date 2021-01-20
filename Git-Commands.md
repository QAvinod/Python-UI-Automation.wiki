# Clone Repository
1. Clone can do with https:// (or) ssh
2. SSH keys associated with your account **(Settings -> SSH)**

git clone https://github.com/QAvinod/Python-UI-Automation.git

git clone git@github.com:QAvinod/Python-UI-Automation.git

# Add upstream Repository
1. git remote add upstream **URL** 

# Change Origin name
1. git remote rename origin **Your choice**

# Raise Git Pull request
1. Git fetch origin 
2. Git merge origin/master
3. git status
4. git add --all / git add **file name**
5. git commit -m"your comment"
6. git push origin/master

# switch to new branch
1. git fetch origin
2. git branch
3. git checkout **branch name**
4. Git pull
5. git push origin **branch name**

# store your credentials before push
git config credential.helper store