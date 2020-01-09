Jenkins is the industry standard for this type of Task. The main goal here is to build, test, And deploy the code with the Developer working environment status (dependencies needed for the Code to work Correctly)

after the Correct installation of Jenkins as described above Jenkins should be installed with following plugins

* GitHub plugin
* Pipeline 
* Pipeline: GitHub Groovy Libraries 
* ShiningPanda Plugin
* SSH Credentials Plugin
* SSH plugin 
* Pyenv Pipeline
* along with the Jenkins default installation plugins

 you can install any plugin that might do the same tasks as above

                  install Docker on the CICD server 

                  official documentation - https://docs.docker.com/install/linux/docker-ce/ubuntu/

                  install python on the CICD Server

                  A useful documentation - http://ubuntuhandbook.org/index.php/2017/07/install-python-3-6-1-in-ubuntu-16-04-lts/

                  add the Jenkins user to the sudoers and docker group
                  
                  initialize a pipeline environment and configure Jenkins tasks with groovy code /(pipeline syntax)
                  Jenkins file for such a pipeline environment is given in the Github repository

                  https://github.com/thusharajayakody1/main_networkautomation_builds/blob/master/jenkinsfile