## Software used by the team
* Discord
* CLion
* Git/Github (obviously)

## Naming Convention (Must)
* _tab_: 4 spaces
* _local variable_: localVariable
* _class variable_: classVariable
* _function_: FunctionName
* _class_: ClassName
* _enum_: E_ENUM_NAME
* _constant_: CONSTANTE_NAME
* _namespace_: NamespaceName

Each function in the Engine that should be accessed from the Launcher (i.e. accessed from a dll)
_must_ be declared with the macro `BWATAPI` (defined in Engine/Core.hpp) before them.

## Include Guards
You _should_ use include guards of this format `#ifndef PROJECT_FILEPATH_FILEEXT`
for example `Engine/Math/Quaternion.hpp` should contain the include guard
`#ifndef ENGINE_MATH_QUATERNION_HPP`

## Github projects organization
There is one project per module.

Each feature to implement _should_ correspond to an issue,
assigned to the corresponding project

## Git workflow
* _master Branch_: This branch should contain the latest release of the project
* _dev Branch_: This branch should contain the latest commit of the project

You _might not_ want to commit directly on those branches excepted for special cases

Each time you develop a feature, you _should_ create a branch from the
dev branch named according to the format "CategoryName/featureName"

Once your feature is ready to be merged back to dev you _must_ open a Pull Request
and eventually assign people to review the code before merging

## How to get working (**IMPORTANT**)

Get the repo & the submodules
```bash
# if you're cloning the repo for the first time
git clone --recursive -j8 git@github.com:Meisterlama/BwatEngine.git
# if you already have the repo but need the submodules
git submodule update --init --recursive
```

Don't forget to add the isart remote and push as mirror
```bash
git remote add isart ISART_REPO_ADRESS # replace ISART_REPO_ADRESS by the actual git adress
git push isart --mirror
```

## CMake projects
At the moment, there are a lot of "unused" targets in the CMake target
(They are actually useful but you _should not_ have to build them manually)
The only target that might interest you are :
* Engine
* Editor
* Game
* Launcher
* TestSuite

Engine, Editor, and Game are libraries, and Launcher is the executable. You can set option
`BWAT_EDITOR_ENABLED` to `ON` to build with the editor
TestSuite is an executable running all the tests in the directory `tests`. It should appears only if option `BWAT_ENGINE_TEST_ENABLED` is set to `ON`

## Documentation
The documentation is available [here](https://meisterlama.github.io/BwatEngine/)
To document a function, you _must_ use [Doxygen-style documentation](https://www.doxygen.nl/manual/docblocks.html)
The documentation pages are in `docs/source` and the pages _must_ be generated for the documentation to be visible.
Theses pages are written in RST and you can refer to [this link](https://breathe.readthedocs.io/en/latest/)
and [this link](https://www.sphinx-doc.org/en/master/usage/index.html) to get started