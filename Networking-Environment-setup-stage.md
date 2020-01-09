Due to many reasons, these codes should be deployed in a real environment with real routers and switches and other networking
                    Equipment will best serve its purpose. Since Availability, if such resources are not within my reach, this project was done on a virtualized environment of router images/ switch images of cisco within GNS3 Virtual machine. 

                    Project resources are as follows.

                    Router Image - vios-adventerprisek9-m.vmdk.SPA.156-2
                    switch Image - vios_l2-adventerprisek9-m.vmdk.SSA.152-4.0.55.E
                    network docker - https://www.gns3.com/marketplace/appliance/network-automation 
                      
                    These were initially used. but networks dockers were created for the python code using jenkins build environment hence installation
                    only needed for testing purposes of the code.

                    Prerequisite - The Unixlike Docker in the topology should be able to access all the network devices in the Topology.

                    After the installation of QEMU images in the GNS3, planned topology was recreated in GNS3 as Follows.

                    A successfully recreated GNS3 network topology should be something like Follows.