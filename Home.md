SpookyStuff
===========

**SpookyStuff** is a fast and simple query engine for web scraping/data enrichment/acceptance QA. It aims to allow unstructured web resources being queried and linked like a relational database.

**SpookyStuff** is the fastest and most scalable of its kind, with a speed record of querying 330404 dynamic pages per hour on 300 cores.

**SpookyStuff** is tightly integrated with Spark ecosystem and can export structured data directly as RDD and Spark SQL table.

Powered by
-----------
- Apache Spark
- Selenium
    - GhostDriver/PhantomJS
- JSoup
- Apache Tika
- (build by) Apache Maven
    - Scala/ScalaTest plugins
- (deployed by) Ansible
- Current implementation is influenced by Spark SQL and Mahout Sparkbinding.

![Apache Spark](http://spark.apache.org/images/spark-logo.png) ![Selenium](http://docs.seleniumhq.org/images/big-logo.png) ![PhantomJS](http://phantomjs.org/img/phantomjs-logo.png)

![Apache Tika](http://tika.apache.org/tika.png) ![Build by Apache Maven](http://maven.apache.org/images/logos/maven-feather.png) ![Ansible](https://support.ansible.com/system/logos/2070/1448/ansible_logo.png)


Demo
-----------
[Click me](http://ec2-54-183-195-216.us-west-1.compute.amazonaws.com:8888/notebooks/all_inclusive_do_not_create_new_notebook.ipynb) for a quick impression.

This environment is deployed on a Spark cluster with 8+ cores. It may not be accessible during system upgrade or maintenance. Please contact a committer/project manager for a customized demo.