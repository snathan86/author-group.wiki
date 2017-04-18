* [Prerequisites](https://github.com/snathan86/author-group/wiki#prerequisites)
* [Run application](https://github.com/snathan86/author-group/wiki#run-application)
* [Steps to build each components(In case of binary compatibility issues)](https://github.com/snathan86/author-group/wiki#steps-to-build-each-componentsin-case-of-binary-compatibility-issues)

# Prerequisites
### Softwares
     Scala version : 2.11.8
     sbt version   : 0.13.13
     Java version  : 1.8+
     Spark: 2.1.0

### Installation on Ubuntu/Mac:
    Use brew instead of apt-get for Mac

    sudo apt-get install java  (**required**)
    sudo apt-get install scala (optional)
    sudo apt-get install sbt   (**required**)
### Spark set up
* Download spark and unarchive:

       wget http://d3kbcqa49mib13.cloudfront.net/spark-2.1.0-bin-hadoop2.7.tgz

       incase above link is broken , download it directly from http://spark.apache.org/downloads.html or obtain a new link from same page
       tar -xf spark-2.1.0-bin-hadoop2.7.tgz

* Below optional steps are to add spark bin into the path(you could directly use it like, /path_to_spark_extracted_dir/bin/spark-shell):

       sudo mkdir -p /usr/local/spark/
       sudo mv -r spark-2.1.0-bin-hadoop2.7/* /usr/local/spark/
       Edit ~/.bashrc add export PATH=$PATH:/usr/local/spark/bin
       source ~/.bashrc
       sudo chmod 777 -R /usr/local/spark

# Run application
	I have packed main spark-job and its dependencies into a jar and added in web project, so downloading it might take a while due to the size

	1. git clone https://github.com/snathan86/author-group-web.git

	2. cd author-group-web/

	3. chmod 777 run_app.sh

    4. Edit spark-submit statement based on  your spark configuration and input file path placement
           eg.
		/Users/svijayaraja/sparkPlace/spark-2.1.0-bin-hadoop2.7/bin/spark-submit --class "medline.articles.Main" --master local[2] libs_local/medline.jar /tmp/exercise/input/med.json

    5. ./run_app.sh
         Note: First time it might take some time as webapp has to download all dependencies

# Steps to build each components(In case of binary compatibility issues)
### Commons/Models:
     git clone https://github.com/snathan86/author-group-model.git

     cd author-group-model/

     sbt publish-local
### Spark-job:
    git clone https://github.com/snathan86/author-group.git

    cd author-group

    sbt compile assembly

    spark-submit --class "medline.articles.Main" --master local[2] target/scala-2.11/medline.jar /tmp/exercise/input/med.json

### Web app:
    git clone https://github.com/snathan86/author-group-web.git
    
    cd author-group-web/

    sbt run
