# Maintenance work

We must **define a maintenance plan** and execute it. In order to define it, we should take take into account the PMD and Findbugs reports. We have to **prioritize bugs or code smells** such tools detected and decide what we are gonna to fix.

## Maintenance Plan
Firstly we have **modified the pom** we already had in order to **generate** all the necessary **reports** to execute the maintenance work. The idea is creating two **branches** known as `Maintenance Branch 1` and `Maintenance Branch 2`  from the main one. In the first branch Alberto will commit the necessary changes from the Exception and Person classes, therefore Carlos will commit the necessary changes from the Transport class in the second branch. When the necessary maintenance changes are done, a pull request petition will be made to add the changes to the main branch.

### Plugins Added through maven

* [PMD]( https://maven.apache.org/plugins/maven-pmd-plugin/)
* [Findbugs](https://gleclaire.github.io/findbugs-maven-plugin/)
* [Checkstyle](https://maven.apache.org/plugins/maven-checkstyle-plugin/)
* [JXR](http://maven.apache.org/jxr/maven-jxr-plugin/)
* [JavaDoc](https://maven.apache.org/plugins/maven-javadoc-plugin/)

### Initial Maintenance State (Main branch)

[![Maintenance-p1.png](https://i.postimg.cc/J4G7ydnP/Maintenance-p1.png)](https://postimg.cc/svCCqm5h)
[![Maintenance-p2.png](https://i.postimg.cc/tRmpHt5P/Maintenance-p2.png)](https://postimg.cc/MXRh7BgK)
[![Maintenance-p3.png](https://i.postimg.cc/wv48gghH/Maintenance-p3.png)](https://postimg.cc/mz96SxX6)

### A study of possible changes 

There are some changes that can be done in order to **significantly improve** our code. As the **project** is **quite small** we can easily identify changes that can be applied to different classes. We are going to consider the following changes:

| Class        | ErrorMsg                                                                                      | Lines                               | Impact | Impact description                                                                                                                               |
| ------------ | --------------------------------------------------------------------------------------------- | ----------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| All          | Package name contains upper case characters                                                   | 1                                   | HIGH   | It affects all the classes since we have to change the name of the package                                                                       |
| ...Exception | Parameter 'errorMessage' is not assigned and could be declared final                          | 4                                   | LOW    | if parameter will not be assigned again it is better to declare it final, we just have to declare it as final                                    |
| Person       | Avoid excesively long variable names like essentialProfesion                                  | 6 and 10                            | LOW    | Long variables can easily be modified, but we have to use a name that is easily recognizable                                                     |
| Person       | Variables should start with a lowercase character like 'COVIDPassport'                        | 7 and 10                            | LOW    | Long variables can easily be modified using a name that is easily recognizable                                                                   |
| Person       | Private field X could be made final; it is only initialized in the declaration or constructor | 5,6,7 and 8                         | LOW    | if parameter will not be assigned again it is better to declare it final, we just have to declare it as final                                    |
| Person       | Parameter X is not assigned and could be declared final                                       | 10                                  | LOW    | if parameter will not be assigned again it is better to declare it final, we just have to declare it as final                                    |
| Transport    | Parameter X is not assigned and could be declared final                                       | 11,49,55                            | LOW    | if parameter will not be assigned again it is better to declare it final, we just have to declare it as final                                    |
| Transport    | Found 'DD'-anomaly for variable 'price'                                                       | 56-99                               | MEDIUM | A recently defined variable was redefined. In this case, price was redefined as we are calculating it according to the level and person age      |
| Transport    | Avoid using Literals in Conditional Statements                                                | 59,61,66,67,69,74,75,80,81,83,89,91 | MEDIUM | We can create an interface with all the variables and reductions according to the levels and person age, so it is easier to recognize and modify |
| Transport    | Avoid unnecessary if…then..else statements when returning booleans                            | 126-138                             | LOW    | Avoid unnecessary / complicated code for helping reading comprehension                                                                           |
| Transport    | A method should have only one exit point, and that should be the last statement in the method | 127,135                             | LOW    | We can change that by using one variable and reducing the code to just 1 exit point                                                              |
| Transport    | Private field X could be made final; it is only initialized in the declaration or constructor | 5,9                                 | LOW    | if parameter will not be assigned again it is better to declare it final, we just have to declare it as final                                    |
| Transport    | Avoid excesively long variable names like essentialProfesion                                  | 7                                   | LOW    | Helps reading comprehension for future developers when doing maintenance, we just have to change variable name                                   |
| Transport    | Possible God class                                                                            | 5                                   | HIGH   | We would have to restructure the code as this error message is beacuse the Class do too many things. It is related with OOP                      |    

All these changes are **preventive**, as there is not a change in the requirements. They are just **good practices** for better comprehension.

After analyzing the possible changes and their impact. We decided to make the following changes:
                          
| ChangeID | Class        | ErrorMsg                                                                                      | Lines                               | Priority |
| ------- | ------------ | --------------------------------------------------------------------------------------------- | ----------------------------------- | -------- |
| 1       | All          | Package name contains upper case characters                                                   | 1                                   | 1        |
| 2       | ...Exception | Parameter 'errorMessage' is not assigned and could be declared final                          | 4                                   | 3        |
| 3       | Person       | Avoid excesively long variable names like essentialProfesion                                  | 6 and 10                            | 3        |
| 4       | Person       | Variables should start with a lowercase character like 'COVIDPassport'                        | 7 and 10                            | 3        |
| 5       | Person       | Private field X could be made final; it is only initialized in the declaration or constructor | 5,6,7 and 8                         | 3        |
| 6       | Person       | Parameter X is not assigned and could be declared final                                       | 10                                  | 3        |
| 7       | Transport    | Parameter X is not assigned and could be declared final                                       | 11,49,55                            | 3        |
| 8       | Transport    | Avoid using Literals in Conditional Statements                                                | 59,61,66,67,69,74,75,80,81,83,89,91 | 2        |
| 9       | Transport    | Avoid unnecessary if…then..else statements when returning booleans                            | 126-138                             | 2        |
| 10      | Transport    | Private field X could be made final; it is only initialized in the declaration or constructor | 5,9                                 | 3        |
| 11      | Transport    | Avoid excesively long variable names like essentialProfesion                                  | 7                                   | 3        |

Possible changes that are not going to be made:

* **A method should have only one exit point, and that should be the last statement in the method**. This is a minor change that is not really important. In addition, personally we think that in some cases it can simplified the code instead of making it too complicated.
* **Found 'DD'-anomaly for variable 'price'**. This change is because a recently defined variable is redefined. This is ominous but don’t have to be a bug.
* **Possible God class**. It has such a really big impact redefining this class and the different functionalities of it, that we consider is not even worth it to change it.

| ChangeID | Worker             | Date to be submitted |
| ------- | ------------------ | ------------------- |
| 1       | Carlos and Alberto | 27-en               |
| 2       | Alberto            | 02-feb              |
| 3       | Alberto            | 02-feb              |
| 4       | Alberto            | 02-feb              |
| 5       | Alberto            | 02-feb              |
| 6       | Alberto            | 02-feb              |
| 7       | Carlos             | 02-feb              |
| 8       | Carlos             | 02-feb              |
| 9       | Carlos             | 02-feb              |
| 10      | Carlos             | 02-feb              |
| 11      | Carlos             | 02-feb              |

We are going to **create an issue for each change** in order to track the possible changes we made.

Once the name of the package has been changed, we would **work individually** in each change. In order to do that, each worker has created a branch for developing the changes.

_**Maintenance-Branch-1**_ In this branch, **Alberto** committed the changes for the maintenance part.

_**Maintenance-Branch-2**_ In this branch, **Carlos** committed the changes for the maintenance part.

### Integration of the changes

Once all the changes are committed, we **had merged the branches** created by each developer with the Maintenance branch. So we can see the final state with all the changes

#### Final State

[![Maintenance-p9.png](https://i.postimg.cc/kGckDVnM/Maintenance-p9.png)](https://postimg.cc/m1Pd5gzK)

In this state, we can see how we have **fixed all the problems** that we decided to change.

#### Release

Once, all the changes are in the maintenance branch, we **merge then into main** to create a new **release**. In this release the **version (M.m.p)** changes as we have made some changes **incrementing the patch version**.
 

