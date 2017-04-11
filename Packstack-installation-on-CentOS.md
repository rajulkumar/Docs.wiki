1. Configure ssh with new ssh-keys so that each node could access each other
   This is not required on single node installation. Else controller node should be able to access other nodes as root OR the node on which packstatck is running should be able to access other nodes as root.

2. install the openstack repo
	* yum install centos-release-openstack-ocata.noarch

	  Change the version name to the required version    

        * yum update -y
	
        * yum install openstack-packstack.noarch
	
	* packstack --gen-answer-file=<ANSWER_FILE>
           
          This will generate and answer file with all the required initial configurations. Modify this file for the required services and configs to set during installation.
	
	* configure mariaDB repo if not present and requires an installation. Copy the below text to /etc/yum.repos.d in a file called MAriaDB.repo  
        [mariadb]   
	name = MariaDB   
	baseurl = http://yum.mariadb.org/10.1/centos7-amd64   
	gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB   
	gpgcheck=1   

	* packstack --answer-file=<ANSWER_FILE>