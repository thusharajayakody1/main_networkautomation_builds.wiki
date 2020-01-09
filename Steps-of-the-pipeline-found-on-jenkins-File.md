pipeline steps - 

clearing workspace - this clears the Jenkins workspace folder before the start of the build

Git checkout - this step will clone the git repository to the Jenkins workspace folder

Building Python on the virtual environment - This step uses the dependencies file on the Git repository cloned along with python installation of 
                                         present in the local server to create a python virtual environment on which the python file can be tested. for the second time. (this was once tested in out virtual env of GNS3).
                                         Pyenv plugin or the shinningpanda plugin is used here. Either one can be used.

Building the Docker image - this step will use the Dockerfiles present in the Git repository that was initially cloned to the workspace folder
                            To create the Docker container that helps contain the environment For the deployment server.

Pushing image to the Dockerhub - THE Created Docker image will be pushed to Dokerhub via Jenkins

Prune Docker - this step removes the created Docker images from the CICD server. Or the images will take up space in the server each time a 
               a Build is kicked off.

Deploying - firstly an SSH agent is contacting the amazonec2 server which is preinstalled with Docker 
            establish a secure connection and then pull the docker image from Docker hub and its run on the Deployment server

            Ideally the deployment server should be the admin machine present in the Topologies which can SSH to the the Routers and Switches
            but this is a demonstration and I have no access to a production level environment of such Complexity Currently. so the Deployment  
            server is an Amazon EC2 instance. But the same concept will work if its run on a Enterprise network. which enables a network CICD 
            Process. because the test environment GNS3 runs Docker image to test our Python code for the first time.


Clear workspace - this Clears the Jenkins workspace after the pipeline is successful.