Welcome to the challenge page, where project outline and challenges are defined.

# Project Outline

* **`.vscode` contains Visual Studio Code specific config.**
   * `actions.json` contains pre-defined commands for compiling or building objects
   * `rpglint.json` contains lint configuration for the RPGLE language.
* **`qddssrc` contains both display file and SQL table source code**
   * `department.table` & `employee.table` are sources for creating SQL tables
   * `depts.dspf` & `emps.dspf` are display file sources
* **`qrpgleref` is a directory that has copybooks/includes/headers**
* **`qrpglesrc` is used to store RPGLE code**
   * `depts.pgm.sqlrpgle` is used to display data from the `department` table, and uses the `depts` display file
   * `employees.pgm.sqlrpgle` is used to display data from the `employee` table, and uses the `emps` display file

# Challenges

## Ensure your path is setup for your user profile

If you're using bash, make a `.bashrc` file in your home directory with the following content:

```sh
PATH=/QOpenSys/pkgs/bin:$PATH
```

## Building with make

It is possible to build this project with make using the follow command:

`gmake BIN_LIB=LIBRARY OPT=*EVENTF`.

You can also build it through Visual Studio Code when the project is open in the workspace and connected to a system:

<img width="621" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/147d265c-8c52-44b8-94d8-bd5e1a5ecb8a">

## Building with ibmi-bob

It is possible to build this project with ibmi-bob using the follow command:

`makei build -e verlibcsy=LIAMA`

You can also build it through Visual Studio Code when the project is open in the workspace and connected to a system:
