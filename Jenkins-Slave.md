# Building Jenkins slave

Below versions of Jenkins are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu (16.04, 18.04) have `2.138.1`

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _Please refer [Jenkins installation steps](https://github.com/linux-on-ibm-z/docs/wiki/Building-Jenkins) to install Jenkins master._

# Step 1: Install prerequisites  

*	RHEL (7.4, 7.5, 7.6)
	
	* With IBM SDK 
		```
		sudo yum install -y openssh-server java-1.8.0-ibm java-1.8.0-ibm-devel tar wget 
		```
		
	* With OpenJDK 
		```
		sudo yum install -y openssh-server java-1.8.0-openjdk-devel tar wget 
		```
		
	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
		```
		sudo yum install -y openssh-server tar wget curl 
		```
		
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
		
*	SLES (12 SP3, 15)  

	* With IBM SDK 
	
		```
		sudo zypper install -y openssh java-1_8_0-ibm java-1_8_0-ibm-devel tar wget dejavu-fonts awk
		```
		
	* With OpenJDK 
	
		```
		sudo zypper install -y openssh java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget dejavu-fonts awk
		```
		
	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
	
		```
		sudo zypper install -y openssh curl tar wget dejavu-fonts awk
		```	
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*	Ubuntu (16.04, 18.04)  

	* With IBM SDK 
	
		```
		sudo apt-get update 
		sudo apt-get install -y openssh-server wget
		```
		* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).
		
	* With OpenJDK 
	
		```
		sudo apt-get update 
		sudo apt-get install -y openssh-server wget openjdk-8-jdk 
		```
		
	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
	
		```
		sudo apt-get update
		sudo apt-get install -y openssh-server tar wget libfontconfig1
		```	
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

# Step 2: Configure Jenkins master credentials

  * Generate SSH key
  
      ```
		su - jenkins
		ssh-keygen
      ```
  
  * Setup credentials on Jenkins master
    - From Jenkins dashboard -> Credentials add credentials(System -> Global) and put following parameters:  
      
      Kind: SSH Username with private key  
      Scope: Global  
      Username: jenkins  
      Private key: Check 'enter directly' and paste private key(id_rsa) generated in above step.  

    - Save the details

# Step 3: Set up Jenkins slave node  

  * Create jenkins user on slave node e.g. slave_node1
  ```
      useradd -m -s /bin/bash jenkins
      passwd jenkins
  ```

  * Run following command on master to copy SSH key to slave node 
  ```
	ssh-copy-id jenkins@slave_node1_ip
  ```

# Step 4: Add slave node on Jenkins master

  * On the Jenkins dashboard, follow the steps 
    
	- From Manage Jenkins -> Manage Nodes -> New node -> Permanent node
	- Fill following details:
  
	    - Name: slave_node1  
	    - Remote root directory: /home/jenkins  
	    - Labels: slave_node1  
	    - Launch method: Launch slave agent via SSH.   
	      - Host: IP address of slave_node1  
	      - Credentials: jenkins(created in Step 2)  
	      - Host Key Verification Strategy: Known hosts file Verification Strategy  
	    - Save the details & launch the node. 

_**Note:** In case of error "The specified internal directory should be fully accessible to the remoting executable", give required permissions to /home/jenkins directory on slave node._

# Step 5: Execute a job on the slave node

  * Create a new job or click on configure for existing job and select 'Restrict where this project can be run' and put slave_node1 as 'Label expression'. 

  * Save and allow the job to build.


### References:

Setting up Jenkins master slave](https://wiki.jenkins.io/pages/viewpage.action?pageId=75893612)

Setting up Jenkins on Ubuntu(https://www.howtoforge.com/tutorial/ubuntu-jenkins-master-slave/)




