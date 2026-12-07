- .gitignore 
.venv/
__pycache__/
.env
The file whose name is contained within gitignore won't be upload to github

- remote 
repo 
branch1 (main)
branch2(side1)
- local
branch1 (main) 

git push (push)
git add helloworld.c++ (add a file to the git list so it can be pushed)
git status (show if the local branch is up-to-date with the remote one)
git commit -m helloworld
git push --set-upstream origin main  : push and make the local branch track the remote origin repo's branch (main)
git remote add https://github.com/Username/Reponame.git
git remote remove


