Welcome to the comp335-group-project wiki!

The purpose of this wiki is to document the work of COMP335 Group 15.

# Distributed System Job Scheduler

Group 15 is:
* Ellis ([eabrahams](https://github.com/eabrahams))
* Jonathan ([Ourous](https://github.com/Ourous))
* Arman ([emoxeon](https://github.com/emoxeon))

## Introduction
The purpose of this project is to create a job scheduler for a distributed system. For development of this project, we are using a discrete event simulator (DES) using a client-server model. The server is provided by the university, and Group 15 will implement the client.

The DES is a server which listens on a socket and communicates with a client. Once a client connects and authenticates, the server writes an xml file which contains information about the servers being simulated. The server then sends information about a job over the socket and awaits a reply from the client either requesting further information or scheduling the job. This step repeats until there are no jobs left. 

### The three components of the client:
* code for communication with the server, which uses a socket connection
* code for system configuration, which parses XML data output by the server and stores information about the distributed system being simulated
* code to run the scheduling algorithms

## Overview of Stage 2
Stage 1 implemented the allToLargest algorithm which sends all jobs to the largest server available. This was very inefficient. The vast majority of the jobs had no need for the amount of resources available on that server, and attempting something of this nature in a real-world scenario would be needlessly expensive and wasteful. For Stage 2 of this project, we attempt to implement three new algorithms which will be more efficient than the original allToLargest algorithm. In particular, the [Best-Fit](https://github.com/eabrahams/comp335-group-project/wiki#best-fit-ellis) and [Worst-Fit](https://github.com/eabrahams/comp335-group-project/wiki#worst-fit-jonathan) algorithms are much more efficient than allToLargest as they take into account the max capacity of a server and the amount of available resources a server has at any given time. [First-Fit](https://github.com/eabrahams/comp335-group-project/wiki#first-fit-arman), while comparatively simple, works quickly and does not waste resources, though the resulting execution of jobs is usually slower and thus slightly less efficient.

The following new algorithms are implemented:
* [First-Fit](https://github.com/eabrahams/comp335-group-project/wiki#first-fit-arman) (FF), implemented by Arman
* [Best-Fit](https://github.com/eabrahams/comp335-group-project/wiki#best-fit-ellis) (BF), implemented by Ellis
* [Worst-Fit](https://github.com/eabrahams/comp335-group-project/wiki#worst-fit-jonathan) (WF), implemented by Jonathan

## Design
Stage 1 was implemented using the Java programming language. After Stage 1 was completed, the project split into two channels. In one channel, Arman continued development using Java, while Ellis and Jonathan began work on a separate implementation using C. 

### The Java Implementation
The Java code makes use of libraries provided Java's standard class libraries so that the implementation is overall very simple. There are only three classes in the project, and there are no dependencies on external libraries. The three classes are:
* Job.java
* Server.java
* Client.java


#### Job.java
This class stores data about a job sent from the server. It is analogous to a C-style struct, as its main purpose is to store the properties of a job, of which there are six in total:
* the time it was submitted
* the id of the job
* the estimated amount of time it is estimated the job will take (in seconds)
* the number of cores required for the job
* the amount of memory required for the job (in megabytes)
* the amount of secondary storage space required for the job (in megabytes)

An additional variable is included in each instance of the class called 'complete' which marks whether a job has been completed or not. This is not used by any algorithm at this time.

#### Server.java
This class stores data of servers. So the main purpose of this class is to store the properties of a server, of which there are seven in total:
* the type of server
* the state of server
* the ID of a server
* the time available 
* the number of cores
* the amount of memory
* the amount of secondary storage space
Additional method includes ‘compareJob’ for comparing between multiple jobs.

#### Client.java
This class is where the algorithms are implemented. Here an array list of Job and Server are created. The method ‘lineReader’ takes Socket object as parameter and returns a String. The most important method is ‘scheduleJob’ which schedules the job according to the passed algorithm. The Client function initiate a new socket connection with the ip and port.
In the main method the ‘algorithm’ variable takes a value depending on passed algorithm (ff for first fit, bf for best fit and wf for worst fit).
The implementation of the First-Fit algorithm is described in the algorithms section.


### The C Implementation
While described as a C project, this is actually a hybrid C/C++ project. If one looks through the makefile present at the top of each of the C branches, one will see calls to both a C compiler and a C++ compiler. The C compiler compiles .c files and the C++ compiler compiles .cpp files, with the C++ compiler being used to link object files together once compilation has finished. 

This implementation is, at present, three separate branches in the git repository:
* cbestfit contains an implementation of the Best-Fit algorithm
* cworstfit contains an implementation of the Worst-Fit algorithm
* cstage2 contains code which is used by the first two branches

Development specific to each algorithm happens in a branch specifically for that algorithm while common features are placed in the cstage2 branch. The cstage2 branch is then regularly merged into the other two branches. 

This section will document the cstage2 branch.

The C implementation of the project makes use of two external libraries: tinyxml and PCRE2.

One key data structure used by most functions in the project is the resource_info struct (defined in resource_info.h) which contains fields for number of cores, amount of memory (in megabytes) and amount of storage (in megabytes). The server_info structs, server_type structs and job_info structs contain resource_info structs allowing simplified comparisons of required and available resources.

Note: all .c and .cpp files except main.c can be assumed to have an associated .h file containing function prototypes, type definitions, and preprocessor information.

#### socket_client.c
This file contains functions for communication over a network socket. The client_init() function takes an address and port, and uses these to set up a socket connection. Once this is done, it sends the messages "HELO" and "AUTH comp335" and checks the responses. If everything is correct, it returns a struct containing the socket file descriptor. Functions to send and receive messages over the socket are also implemented.

#### system_config.cpp
This file contains a great deal. The header defines several structs and functions for reading, writing and updating the client's knowledge of the distributed system.

Structs:
* server_type   contains the name, number of instances, boot time, rate and maximum resource capacity of each server type
* server_info   contains a pointer to a server_type struct which defines what type of server this is, as well as the type-unique identifier, the current state of the server, the available time and the available resources
* server_group  contains a collection of servers with no guarateed order. Its only fields are a pointer to pointers of server_info structs and an integer type showing the number of servers in the group.
* system_config this is the core of the file. It contains a collection server_type structs containing of all server types in the distributed system, as well as a collection of server_info structs pointing to all servers in the distributed system. The C++ version of this struct also contains functions to update the configuration, get a specific type by name and get the first of a specific type (with some memory/pointer magic to allow access to all servers of that type).

Also defined in this header are the functions mentioned in the system_config struct description (available to C as well as C++), as well as several others for freeing the memory of certain structs. 

Of particular note is the function updated_server_by_avail() which takes a system_config struct pointer, socket_client struct pointer and resource_info struct, and returns a server_group struct of servers sent by the server in response to a RESC Avail command built using the resource_info struct's fields. It also updates the system configuration so that information about these servers is more up-to-date. 

The system_config.cpp file shows many of the strengths that come with including C++ in this project. Of note are the built-in vector type (as used in the parse_config function) gives us access to a simple variable length collection, and the stringstream class (as used in the update functions) makes parsing strings safer and easier than sscanf, and is not nearly as complicated as using regular expressions, which was implemented for the C portions of this project (seen in the stringhelper.c file). Parsing XML is a complicated affair at the best of times, so having features like this makes our job far easier. 

Further, all the update functions call the function process_update(), which uses the socket client to get information about servers from the main server. The vector class is put to good use here - it is uncertain exactly how many times the server will respond with more data about servers, but the vector class allows the code to simply add more to a collection without worrying about memory allocation. The function can simply loop continuously, pushing data to a vector class, until "." is sent by the server.

#### job_info.cpp
This file's header contains a definition for the job_info struct which contains 4 fields (and an additional two functions in C++). The fields are:
* submit_time - the time the job was submitted to the client
* id - the unique id of the job
* est_runtime - the estimated amount of time in milliseconds required for the job
* req_resc - a resource_info struct containing the resources required to run the job

The file also contains the job_can_run() function which takes a job_info struct pointer and a resource_info struct, then checks if the resources defined in the resource_info struct are greater than or equal to the corresponding resources stored in the job_info struct.

The final function in this file is job_fitness(), which takes the same arguments as job_can_run(), but simply calculates the difference between the job's required cores, and the cores available in the provided resource_info struct.

#### algorithms.c
This file contains a function called run_algorithm() which takes a socket_client pointer and a function pointer. Each algorithm in this stage follows the same set of basic steps:
1. read system.xml
2. get job
3. get RESC information of all servers
4. choose server for job
5. send job to chosen server
6. repeat from step 2 until no more jobs

The run_algorithm() function handles everything listed here except for step 4, which is handled by the function passed as a pointer to run_algorithm(). This means that each algorithm does not have to do any communication with the server. An algorithm only needs to know about the job that needs scheduling and the system configuration of the distributed system.

This file also contains an implementation of the allToLargest algorithm which was implemented as part of stage 1, but modified to use make use of the run_algorithm() function.

#### main.c
In this file the is main() function which parses command line arguments, initialises a socket client, and runs a scheduling algorithm. 

## Algorithms
### First-Fit (Arman)
The First-Fit was implemented by obtaining a server state, getting a Job as a current job, and an array list of servers. Using for-loop for traversing the list of server, then we used if condition to check whether the current job met the requirement of the server capability. This `copareJob` method was implemented in Server.java class. If the job requirements do not meet the server capability, we pass the first active server with sufficient resource capacity to run the job and finish the algorithm, whereas, if the server meets the criteria for the job, we return that server as the first-fit server. Bellow a simple diagram is shown for the above discription of First-Fit.
![First-Fit Flowchart](https://github.com/eabrahams/comp335-group-project/blob/jfirstfit/Scheduler/src/doc/First-Fit%20diagram.jpg)

### Best-Fit (Ellis)
Best-Fit is implemented by entering a while loop, getting a job from the server, getting information about server resources from the server, and then finding the server with the lowest amount of cores that can still run the job.

Because of the run_algorithm function (described in the [algorithms.c](https://github.com/eabrahams/comp335-group-project/wiki#algorithmsc) section of [The C Implementation](https://github.com/eabrahams/comp335-group-project/wiki#the-c-implementation)), details of getting a job from the server and scheduling the job the the chosen server are already handled. The only thing that needs to be done by the best_fit() function is to choose a server for a specific job.

![Best-Fit Flowchart](https://raw.githubusercontent.com/eabrahams/comp335-group-project/cbestfit/docs/best_fit_flowchart.png)
The best_fit() function creates a pointer to a server called best, a boolean that indicates if best has been found, and an int called best_fitness is created and set to the maximum possible value of a 32-bit signed integer.

The function then loops over every server returned by the RESC Avail command. In each loop, a resource_info struct pointer called resc is defined but not assigned to anything. If the best_found boolean is true, resc is set to the current server's available resources, otherwise it is set to the server's maximum possible resources (defined in system.xml). 

Before this, if best has not been found and the server can run the job with its available resources, then the best pointer is set the the current server and best_fitness is set to the calculated fitness value of this job and the current server. Then best_found is set to true, and the program skips to the next loop.

If the loop goes on instead, and the resources stored in resc are enough to run the job, the fitness value is calculated for the resc variable. Several conditionals are checked and if any of them are true, the best pointer is set to the current server and best_fitness set to the current fitness. The conditionals are:
* best is null
* fitness < best_fitness
* fitness == best_fitness AND server->avail_time < best->avail_time

If none of these are true, the program continues to the next loop. Once the loop finishes, best is returned.

### Worst-Fit (Jonathan)
Worst-Fit is implemented by iterating over the set of available servers from the `RESC Avail` command, returning the server with the most spare capacity for running the job available immediately, or the server with the most spare capacity available within that same server's boot time from now (a sane threshold as required by spec - chosen dynamically). If it can't find server meeting those conditions in the set of available servers, it selects the server with the most spare capacity that is currently busy from the set of all servers.

The step in which the algorithm checks the set of all server is skipped completely by an early function return if either a proper worst-fit or an alternative worst-fit were found in the first step.

![Worst-Fit Flowchart](https://raw.githubusercontent.com/eabrahams/comp335-group-project/cworstfit/docs/worst_fit_flowchart.png)