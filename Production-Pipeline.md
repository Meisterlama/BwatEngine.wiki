## Software used by the team
* Discord
* CLion
* Git/Github (obviously)

## Naming Convention
* _tab_: 4 spaces
* _local variable_: localVariable
* _class variable_: classVariable
* _function_: FunctionName
* _class_: ClassName
* _enum_: E_ENUM_NAME
* _constant_: CONSTANTE_NAME

## Github projects organization
There is one project per module.

Each feature to implement should correspond to an issue,
assigned to the corresponding project

## Git workflow
* _master Branch_: This branch should contain the latest release of the project
* _dev Branch_: This branch should contain the latest commit of the project

You might not want to commit directly on those branches excepted for special cases

Each time you develop a feature, you should create a branch from the
dev branch named according to the format "projectName/featureName"

Once your feature is ready to be merged back to dev you should open a Pull Request
and eventually assign people to review the code before merging

## How to get working

Get the repo & the submodules
```bash
# if you're cloning the repo for the first time
git clone --recursive -j8 git@github.com:Meisterlama/BwatEngine.git
# if you already have the repo but need the submodules
git submodule update --init --recursive
```

Don't forget to add the isart remote and push as mirror
```bash
git remote add isart $(isart_repo_adress)
git push isart --mirror
```

## CMake projects
At the moment, there are a lot of "unused" targets in the CMake target
(They are actually useful but you should not have to build them manually)
The only target that might interest you are :
* Engine
* Editor
* Math
* Documentation (At the moment, this target is broken on Windows, and you should have python3/Doxygen in your PATH)