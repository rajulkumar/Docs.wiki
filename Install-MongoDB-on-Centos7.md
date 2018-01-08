* Add the repository location in the yum directory i.e. create a file mongodb-org.repo in /etc/yum.repos.d and the below repos info
```
[mongodb-org-3.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.4.asc
```
This repo info is for ver 3.4. For other versions, check the MongoDB site for info.

* Check for the repository in the repo list
```
sudo yum repolist
```

* Install the mongodb pacakges
```
sudo yum install mongodb-org
```

* Start the server
```
sudo service mongod start
```

* Check the status and connect to the server using 'mongo' client


