# Maintenance work

We must **define a maintenance plan** and execute it. In order to define it, we should take take into account the PMD and Findbugs reports. We have to **prioritize bugs or code smells** such tools detected and decide what we are gonna to fix.

## Maintenance Plan
Firstly we have created a **branch** known as `Maintenance` from the main one. Then, we have **modified the pom** we already had in order to **generate** all the necessary **reports** to execute the maintenance work.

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
