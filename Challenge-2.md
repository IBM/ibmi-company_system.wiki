Welcome to the challenge page, where project outline and challenges are defined.

# Project Outline

Clone the ibmi-company_system repository to your local device and open it inside of Visual Studio Code.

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

## Code for IBM i tips

* When you open a directory up inside of VS Code and then connect to an IBM i, it can keep changes from your local device in sync with a directory on IBM i (this is called 'Deploy')
* Run Actions with Control+R or Command+R

## Ensure your path is setup for your user profile

If you're using bash, make a `.bashrc` file in your home directory with the following content:

```sh
PATH=/QOpenSys/pkgs/bin:$PATH
```

<!--
## Building with make

It is possible to build this project with make using the follow command:

`gmake BIN_LIB=LIBRARY OPT=*EVENTF`.

You can also build it through Visual Studio Code when the project is open in the workspace and connected to a system:

<img width="621" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/147d265c-8c52-44b8-94d8-bd5e1a5ecb8a">
-->

## Building with ibmi-bob

It is possible to build this project with ibmi-bob using the follow command:

`makei build -e CURLIB=LIBRARY`

You can also build it through Visual Studio Code when the project is open in the workspace and connected to a system:

<img width="615" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/484e9874-c076-45eb-a774-e30d1c8f98f8">

The action to build company_system using ibmi-bob will download the associated output.log and joblog.json files once it is finished. If you're using the IBM i Project Explorer, these can be visualized in the Job Log view:

<img width="850" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/32170854/5bc80b7a-3f5c-4d0f-8b52-5bb260cb5144">

## Ensure your current library is set

If you're using the IBM i Project Explorer, ensure you're building into a unique library. Actions inside of the company_system project put objects into the current library which can be set by resolving the `CURLIB` variable:

<img width="530" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/32170854/9657f80c-3206-4509-9e6e-149a5ea0cdb7">

## Change your first program

Open `mygym.pgm.rpgle` and change the `my text` variable to be something unique and then compile it (using ibmi-bob or `CRTBNDRPG`):

<img width="877" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/8b8a5535-5b75-4860-8c67-d65b43d35480">

Then call it from a green screen:

1. `CALL QCMD`
2. `ADDLIBLE LIBRARY`
3. `CALL MYPGM`

<img width="573" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/3c78070d-6a69-4324-9dce-7def736fe1db">

## Change the department program

First, we need to insert data into the table (`department`) that was created in our library:

```sql
select * from library.department;
insert into library.department 
  (deptno, deptname, admrdept, location) values
  ('AVL', 'Cool department', 'AVL', 'Asheville');
```

Then if you `CALL DEPTS` you will see your new department:

<img width="416" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/e64f7365-c2e3-47dc-af15-5132104e41f3">

### Changing the display file

We are going to add the `location` to our display file (notice the `green` lines on the left to indicate what lines were added):

<img width="1457" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/424b1d53-fa48-4959-9318-846b41824996">

After making changes, use `makei`, `gmake`, or a custom Action to compile this display file:

<img width="618" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/6bdd6df1-a4d9-4076-8c3c-42236c36a862">

### Change the program

Next step is to adjust the program to select the `LOCATION` column into the `Department` structure, and then write it to the `XLOC` subfield.

<img width="678" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/cf253872-03dc-4f6e-a346-eea72d437add">

After making changes, use `makei`, `gmake`, or a custom Action to compile this program.

### Seeing the result

If you `CALL DEPTS` you will see your department location:

<img width="474" alt="image" src="https://github.com/IBM/ibmi-company_system/assets/3708366/16feb996-e318-4aed-bc43-7dde22ec8f6f">

### Bonus step: make a pull request

If you're happy with your change, put your changes into a new `feature` branch and submit a pull request to the repository.