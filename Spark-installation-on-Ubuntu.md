* Go to page http://spark.apache.org/downloads.html and select the type of installation in the drop downs

* From 4. Download Spark: copy the link to the zip

* create a location to download this
```
mkdir spark
cd spark
```

* wget <link copied from the previous step>
```
wget http://d3kbcqa49mib13.cloudfront.net/spark-2.1.0-bin-hadoop2.7.tgz
```

* extract the downloaded zip here
```
tar –xvf spark-2.1.0-bin-hadoop2.7.tgz .
```

* create a link to the unzipped location
```
ln -s spark-2.1.0-bin-hadoop2.7 spar
```

* add an entry to .bashrc file
```
SPARK_HOME=<location of the dir created in the prev step>

export PATH=$SPARK_HOME/bin:$PATH
```

* source the bashrc file to load the changes to the shell
```
source ~/.bashrc
```

* Now the spark is all set to run the shell
```
spark-shell
```