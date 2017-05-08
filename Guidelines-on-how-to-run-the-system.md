# Distributed Task Execution Framework: Run Instructions
This document provides detailed instructions on how to run the **distributed task execution framework** locally. Please take note of the pre-requisites mentioned below before you start.

## Pre-Requisites
1. **Docker** - Preferably _Community Edition Version 17_. We have ```Docker version 17.03.1-ce, build c6d412e``` installed on our MacOS Sierra. For installation steps (Mac) please follow the instructions [here](https://docs.docker.com/docker-for-mac/install/).
2. **Docker Compose** - If you followed the instructions above for Docker installation (on Mac), it should probably have installed ```docker-compose``` for you. We have ```docker-compose version 1.11.2, build dfed245``` installed on our Mac.
3. **Docker Machine** - If you followed the instructions above for Docker installation (on Mac), it should probably have installed ```docker-machine``` for you. We have ```docker-machine version 0.10.0, build 76ed2a6``` installed on our Mac.

## Starting the Docker Containers
Our framework consists of multiple components - some third party applications such as ```RabbitMQ```, ```Zookeeper```, ```MySQL```, and some custom micro-services including ```Orchestrator```, ```Scheduler```, ```API Server```, ```Workers```. To eliminate modifying and re-building of code/images for any configuration change (eg: change of mysql IP-address), we make use of ```docker links```, where-in we link multiple containers and reference services using hostnames.

Please start the Docker containers **strictly** in the order mentioned below to avoid any inconsistencies/failures.

1. **MySQL Database**: Starts MySQL db container and initializes the default user, database.
```cmd
$ docker run --name mysqldb -e MYSQL_ROOT_PASSWORD=root -e MYSQL_USER=admin -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=workloadmgmtdb -d mysql:latest
```

2. **RabbitMQ Broker**: Starts RabbitMQ management container and initializes the default user, vhost.
```cmd
$ docker run --name rabbitmq -p 8085:15672 -d goshenoy/rabbitmq:1.0
```

3. **Zookeeper**: Starts the zookeeper container.
```cmd
$ docker run --name zookeeper --restart always -d zookeeper
```

4. **Orchestrator**: Starts the orchestrator container and links with mysql, zookeeper, and rabbitmq containers.
```cmd
$ docker run --name orchestrator --link mysqldb:mysql.marathon.l4lb.thisdcos.directory --link zookeeper:zookeeper.marathon.l4lb.thisdcos.directory --link rabbitmq:rabbitmq.marathon.l4lb.thisdcos.directory -d goshenoy/workloadorchestrator:2.0
```

5. **Scheduler**: Starts the scheduler container and links with rabbitmq container.
```cmd
$ docker run --name scheduler --link rabbitmq:rabbitmq.marathon.l4lb.thisdcos.directory -d goshenoy/workloadscheduler:2.0
```

6. **Workers**: Starts the worker container and links with rabbitmq container.
```cmd
$ docker run --name workers --link rabbitmq:rabbitmq.marathon.l4lb.thisdcos.directory -d goshenoy/workloadworkers:2.0
```

7. **API Server**: Starts the api-server container and links with orchestrator container.
```cmd
$ docker run --name apiserver --link orchestrator:workloadorchestrator.marathon.l4lb.thisdcos.directory -p 8080:8080 -d goshenoy/workloadapi:2.0
```

## Verifying Setup
If you've followed the steps above correctly and started the containers without any errors, then you should be able to list the containers using the ```docker ps``` command and see output similar to this (**IMP**: There is an extra/optional container ```phpmyadmin``` started in output below. To know it's significance, please check out the EXTRAS/DEBUGGING section):
```cmd
$ docker ps
CONTAINER ID        IMAGE                               COMMAND                  CREATED             STATUS              PORTS                                                                    NAMES
0b525e0a8b58        goshenoy/workloadapi:2.0            "/bin/sh -c 'java ..."   7 days ago          Up 7 days           0.0.0.0:8080->8080/tcp                                                   apiserver
65e5cc19e9c3        goshenoy/workloadworkers:2.0        "/bin/sh -c 'sh wo..."   7 days ago          Up 7 days                                                                                    workers
e432fd4285f3        goshenoy/workloadscheduler:2.0      "/start-scheduler.sh"    7 days ago          Up 7 days                                                                                    scheduler
3ce7f7b046f7        goshenoy/workloadorchestrator:2.0   "/start-orchestrat..."   7 days ago          Up 7 days                                                                                    orchestrator
b930d40eb654        phpmyadmin/phpmyadmin:4.6.4-1       "/run.sh"                10 days ago         Up 8 days           0.0.0.0:80->80/tcp                                                       phpmyadmin
4875767ee016        mysql:latest                        "docker-entrypoint..."   11 days ago         Up 8 days           3306/tcp                                                                 mysqldb
4872c83793e6        zookeeper                           "/docker-entrypoin..."   11 days ago         Up 8 days           2181/tcp, 2888/tcp, 3888/tcp                                             zookeeper
c1d13b2d548c        goshenoy/rabbitmq:1.0               "docker-entrypoint..."   12 days ago         Up 8 days           4369/tcp, 5671-5672/tcp, 15671/tcp, 25672/tcp, 0.0.0.0:8085->15672/tcp   rabbitmq
```

If you see output similar to this - note the number of containers, and see if it matches your output. ```CONTAINER ID``` will be different as it is randomly generated, but ```IMAGE``` and ```NAMES``` should match. Also very important the ```STATUS``` should be always **UP**. If all these match, then congratulations!

## Playing around with the User Interface
The ```API Server``` container has a web-app deployed within a JETTY server, and exposes the User Interface (HTML) on port ```8080```. 

To load the UI, please visit ```http://localhost:8080/workload```. You should see a web page as follows (_**please note**: initially you will see an empty table, because there are no jobs in your mysql database as you just started your container_):

![workload ui](https://gouravshenoy.github.io/images/distributed-tax-ex-ui.png)

You can now play around with the User Interface by submitting jobs and tracking the progress in realtime.

## Extras/Debugging
* Managing the mysql database:
If you want to manage your MySQL database, we recommend starting a ```PHPMYADMIN``` container for mysql, and linking it with the ```mysql``` database container as follows:
```cmd
$ docker run --name phpmyadmin --link mysqldb:mysqlhost -p 80:80 -e PMA_HOST=mysqlhost -e PMA_PORT=3306 -d phpmyadmin/phpmyadmin:4.6.4-1
```
  You can now visit ```http://localhost/``` to open the phpmyadmin dashboard and login using ```root/root``` credentials.

* Managing the RabbitMQ broker:
If you want to manage the ```rabbitmq``` container to check for any blocked messages, etc, visit ```http://localhost:8085``` to open the rabbitmq management dashboard and login using ```airavata/airavata``` credentials.

* Managing the Zookeeper nodes:
If you want to manage the ```zookeeper``` container to track the nodes created, you will need to install zookeeper-cli ```ZKCli.sh```.

* At any point, if you wish to get inside one of the containers (containers are essentially light-weight VMs), and view the logs or check the status, etc; you can do so by SSH'ing into the containers, by making use of the ```docker exec``` command as follows:
```cmd
$ docker exec -it <container-name> bash
```
Example: If you want to get inside the **workers** container, run the following:
```cmd
$ docker exec -it workers bash  
[root@65e5cc19e9c3 spring17-workload-management]# 
[root@65e5cc19e9c3 spring17-workload-management]# ls -l logs/
total 60
-rw-r--r-- 1 root root 21949 Apr 30 17:31 datastaging.log
-rw-r--r-- 1 root root 16582 Apr 30 17:30 jobsubmission.log
-rw-r--r-- 1 root root  8216 Apr 30 17:31 monitoring.log
[root@65e5cc19e9c3 spring17-workload-management]# exit
exit
```

* If you wish to see logs for any container, make use of the ```docker logs``` command as follows (use the ```-f``` flag if you wish to stream the logs in realtime; to exit press CNTRL+C):
```cmd
$ docker logs -f <container-name>
```

## **~~ Thank You ~~**