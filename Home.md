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
    Download spark:
        wget http://d3kbcqa49mib13.cloudfront.net/spark-2.1.0-bin-hadoop2.7.tgz

	incase above link is broken , download it directly from http://spark.apache.org/downloads.html
	or obtain a new link from same page
    unzip:
       tar -xf spark-2.1.0-bin-hadoop2.7.tgz
    **Below optional steps are to add spark bin into the path(you could directly use it like, /path_to_spark_extracted_dir/bin/spark-shell):**

	sudo mkdir -p /usr/local/spark/
	sudo mv -r spark-2.1.0-bin-hadoop2.7/* /usr/local/spark/
	export PATH=$PATH:/usr/local/spark/bin
	source ~/.bashrc
	sudo chmod 777 -R /usr/local/spark

# Run application

# Steps to build each components(In case of binary compatibility issues)