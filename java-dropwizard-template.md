##Introduction
This template will build a gradle + java + drowizard `Hello world` application.

## How to build
In order to build a java-dropwizard project make sure you've read and are using one of the methods described in the  [How-To-Use](https://github.com/maxbalan/gradle-custom-init/wiki/How-to-use) page.
It does not matter which approach you choose [bash script](https://github.com/maxbalan/gradle-custom-init/wiki/How-to-use#use-bash-script) or 
[plugin directly](https://github.com/maxbalan/gradle-custom-init/wiki/How-to-use#use-plugin-directly) you will have to specify the same parameters:

* Required arguments:
    * **--project-type** - set it to java-dropwizard
    
      ```bash
          --project-type java-dropwizard
      ```

* Optional arguments:
    * **--project-target** - set target directory where the project will be created. Default will be set or the directory 
      where the script is being called from e.g.:
      
      ```bash
          --project-target "/foo/boo/project_dir"
      ```
      
    * **--library-version-source** - set the source to a *.propeties* file to override [default provided properties](https://github.com/maxbalan/gradle-custom-init/blob/master/src/main/resources/template/script/CustomInit.properties).
      Set it only in case you wanna override the default library version.
      
      ```bash
          --library-version-source "/foo/boo/FileName.properties"
      ```
      
    * **--group** - set your own group parameter value. Default *--project-target* directory name will be used
    
      ```bash
           --group "foo.project"
      ```
        
    * **--project-structure** - set a package to be created when building a project. Default project structure is:
      
      ```text
          * src
              *main
                  *java
                      *project_files
      ```
      For example you want the package structure to be something like:
      
      ```text
          * src
              *main
                  *java
                      *com
                          *github
                              *project_files
                  
      ```
      
      then set it as follow 
      
      ```bash
           --project-structure "com.github"
      ```
      

A minimal configuration to build it will look like this:

* for bash script:

    ```bash
          sh ExecuteCustomInit.sh --project-type java-dropwizard --project-target "foo/my_project"
    ```

* for direct plugin call

    ```bash
        gradle --project-type java-dropwizard --project-target "foo/my_project"
    ```
