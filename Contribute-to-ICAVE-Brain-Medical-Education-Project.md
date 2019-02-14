## I. Setup Development Environment
### Download and install Unity with the proper version
Unity version must be no lower than 2017.0f3 up to Unity 2017.4.1
### Install Real3D plugin for Unity
[Get Real3D Plugin](https://drive.google.com/drive/u/0/folders/0B3cfEW3Lcqb9NFZyMk02ZS12d0U)
### Clone project repository
```bash
git clone https://github.com/gghg1989/ICAVE-Brain-Medical-Education.git
```
### Open project
Open project by select the cloned folder in unity, which will automatically generate metadata for your project files.

## II. Version Control
### Before you open your project or edit anything
Before you open your project or edit anything, please pull the latest version from git remote.
If you don't do this step, it may lead to fatal merge conflicts
```bash
git pull
```
### After you edit, add, or delete anything from project
After you edit, add, or delete anything of the local project, please push your code to git remote.
1. Add your modification
```bash
git add .
```
2. Commit your code
```bash
git commit -m "YOUR COMMIT"
```
3. Push your code
```bash
git push
```

### Branching
You can create your own branch or fork the repository if needed

## III. Integration
If you want to merge your branched or forked code to master branch or original repo, please send a pull request.
