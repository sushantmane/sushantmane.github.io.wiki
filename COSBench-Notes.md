# Introduction

COSBench - Open Source distributed benchmark tool used to quantify the performance of cloud object storage systems.

Two key components:
 - Driver (COSBench Driver/Load Generator)
   * responsible for workload generation, issuing operations to target cloud object storage and collecting performance statistics.
   * can be accessed via `http://<driver-host>:18088/driver/index.html`
 -  Controller
   * responsible for coordinating drivers to collectively execute a workload, collecting and aggregating runtime status or benchmark results from driver instances, and accepting workload submissions.
   * can be accessed via `http://<controller-host>:19088/controller/index.html`


_Generally, two parts will be involved to access each cloud object storage system: authentication mechanism and object access semantics._


# Installing COSBench

        sudo yum install -y wget unzip java curl nmap-ncat
        wget https://github.com/intel-cloud/cosbench/releases/download/v0.4.2.c3/0.4.2.c3.zip
        unzip 0.4.2.c3.zip
        ln -s 0.4.2.c3 cos
        cd cos; chmod +x *.sh<code>


***

## Scripts
* `start-all.sh/stop-all.sh`					- Start/stop both controller and driver on current node
* `start-controller.sh/stop-controller.sh`			- Start/stop controller only on current node
* `start-driver.sh/stop-driver.sh`				- Start/stop driver only on current node
* `cosbench-start.sh/cosbench-stop.sh`				- Internal scripts called by above scripts
* `cli.sh`							- Manipulate workload through command line

***
## Verifying Install
* Launching COSBench
`sh start-all.sh`

* Checking controllers and drivers
`netstat -anp | grep LISTEN | grep 1*088`

* Testing the Install
`sh cli.sh submit conf/workload-config.xml`
`sh cli.sh info`

* Cancel Workload
`sh cli.sh cancel w1`

* Stop COSBench
`sh stop-all.sh`


# Configuration

* controller
  - configuration for controller; read by controller during its initialization
  - `conf/controller.conf`
* driver
  - configuration for a driver; read by a driver during its initialization
  - `conf/driver.conf`
* workload
  - configuration for workload being submitted

***

## Controller Configuration
* _conf/controller.conf_
* _File format: INI_

* _Sample configuration_

        [controller]
        concurrency=1
        drivers=2
        log_level=INFO
        log_file=log/system.log
        archive_dir=archive
        
        [driver1]
        name=driver1
        url=http://192.168.56.199:18088/driver

        [driver2]
        name=driver2
        url=http://192.168.56.200:18088/driver


[controller]  
  Parameter - Type - Default - Comment
* drivers - integer - 1 - number of drivers controlled by this controller
* concurrency - integer - 1 - number of workloads that can be executed simultaneously
* log_level - string - INFO - TRACE/DEBUG/INFO/WARN/ERROR
* log_file - string - log/system.log - where the log file is stored
* archive_dir - string - archive - where the archived workload results are stored    

[driver<n>]
* name - string - - label used to identify drive node. (not necessarily the node's hostname)
* url - string - - address to access the drive node  

## Configuring the Driver 
* _conf/controller.conf_  _{this file is optional}_
* _File format: INI_
* _Sample configuration_

        [driver]
        name=driver1
        url=htpp://192.168.56.199:18099/driver

## Starting and Stopping Drivers and Controllers
* Drivers  
`sh start-driver.sh`  
`sh stop-driver.sh`
* Controllers  
`sh start-controller.sh`  
`sh stop-controller.sh`

***

## Submitting Workloads

* Defining Workloads

* Submitting workloads  
`sh cli.sh submit conf/s3-workload-config.xml`

* Checking workload status  
`sh cli.sh info`


## Introduction

* Workload is represented as an XML file_ with *workload -> workflow -> work-stage -> work -> operation

		workload:
			- auth
			- storage
			  workflow:
			 	workstage:
			 		- auth
			 		- storage
			 		  work:
			 			- auth
			 			- storage
			 			  operation:



* if necessary, one workload can define one or more work stages.
* execution of multiple stages is sequential, while execution of work in the same work stage is parallel
* for each piece of work, 'workers' is used to tune the load
* auth and storage definitions can be defined at multiple levels, and lower-level definitions overwrite upper-level ones

## Selection of Expressions (Selector)

