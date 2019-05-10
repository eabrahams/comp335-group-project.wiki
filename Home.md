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
The Java code makes use of libraries provided Java's standard class libraries so that the implementation is overall very simple. There are only four classes in the project, and there are no depencies on external libraries.
The four classes are:
* Job.java
* SocketConnection.java
* SystemConfig.java
* Main.java

#### Job.java
This class stores data about a job sent from the server. It is analogous to a C-style struct, as its main purpose is to store the properties of a job, of which there are six in total:
* the time it was submitted
* the id of the job
* the estimated amount of time it is estimated the job will take (in seconds)
* the number of cores required for the job
* the amount of memory required for the job (in megabytes)
* the amount of secondary storage space required for the job (in megabytes)

An additional variable is included in each instance of the class called 'complete' which marks whether a job has been completed or not. This is not used by any algorithm at this time.

#### SocketConnection.java
This class handles communication with the server. It makes use classes from the following packages:
* java.net.Socket
* java.io.PrintWriter
* java.io.BufferedReader
* java.lang.StringBuffer

Additionally, two static variables are included which store the default port used and the local IP Address (this simulation requires the client run on the same machine as the server).

Between the four classes listed is stored everything needed to communicate effectively over a socket. The constructor instantiates the first three to connect to a socket on an address and port. A function called close() is also included which closes the socket.

To send a message, the function PrintWriter.print(string) is used. The println() function provided by the PrintWriter class is not used because at the time this class was first created, the server did not accept newline-terminated messages, so PrintWriter.flush() is used to indicate the end of a message instead.

Once again, newline-terminated strings were not supported by the server when this class was created so the client had to do something else. To receive a message, is uses the BufferedReader.read() function which takes a char array and returns as an integer the amount of characters sent. The function then uses an instance of the StringBuffer class to convert the char array into a string by using the StringBuffer.append() function which takes a char array, the start index (0) and the end index (the value returned by BufferedReader.read()). Once this is done, the resulting string is returned.

An additional function called messageResponse() is implemented which takes two strings as arguments. It sends the first message to the server and then compares the immediate response with the second argument, returning the result of the comparison. This allows for simpler code elsewhere in the code. For instance, when sending "HELO", the only correct response is "OK", so this function makes that interaction very easy.

#### SystemConfig.java
This class is by far the most complicated part of the project. Its purpose to to parse the XML file output by the server, and then store the data in a way that is easily used by other components of the software.
It makes use of a great many libraries from the Java standard class libraries. 

It also creates two sub classes:
* ServerType
* ServerInfo

An enum called ServerState is also created which contains the possible states any individual server can be in.

The SystemConfig class makes use of two instances of the HashMap class (a hash table data structure) to store the servers, with one of the maps containing an ArrayList class (dynamically resizing array) containing instances of the ServerInfo class. The XML data is parsed and the resulting information written into these two collections. 

Functions are implemented in this class which return servers and server types with various parameters. 

Inside the ServerType subclass is stored all information about a server type, including maximum number of cores, amount of memory and amount of storage space. 

Inside the ServerInfo subclass is stored a ServerType variable which links to the type that defines the server, as well as variables listing available resources such as cores, memory and storage space. There is also an update() function in this class which can change the values of the variables that list available resources.

#### Main.java
This class is where the algorithms are implemented. The main() function creates a SocketConnection class, then runs the scheduling algorithm. Once the algorithm has finished, SocketConnection.close() is called and the program exits.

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

### Best-Fit (Ellis)
Best-Fit is implemented by entering a while loop, getting a job from the server, getting information about server resources from the server, and then finding the server with the lowest amount of cores that can still run the job.

Because of the run_algorithm function (described in the [algorithms.c](https://github.com/eabrahams/comp335-group-project/wiki#algorithmsc) section of [The C Implementation](https://github.com/eabrahams/comp335-group-project/wiki#the-c-implementation)), details of getting a job from the server and scheduling the job the the chosen server are already handled. The only thing that needs to be done by the best_fit() function is to choose a server for a specific job.

![Best-Fit Flowchart](https://raw.githubusercontent.com/eabrahams/comp335-group-project/cbestfit/docs/best_fit_flowchart.png)

The best_fit() function creates two pointers to servers stored in the system configuration, one called 'best' and one called 'other'. An int called best_fitness is created and set to the maximum possible value of a 32-bit signed integer. It then enters a loop from 0 to the number of servers returned by the "RESC Avail" command. Inside this loop, an int called fitness is created and set to the same initial value as best_fitness.

The function then branches depending on whether the pointer called best has been assigned a value or not.

If best has not been assigned a value, then a conditional checks whether the current server has enough resources available to run the job. If this is true, then best_fitness is assigned to the fitness value of the job and the server, best is assigned to the current server, and the program is told to skip to the next loop (using the `continue` statement). Otherwise, a conditional checks whether the server's initial resource capacity is capable of running the job, and if this is true, then the fitness variable is set to the fitness of the server to run the job. Three conditionals are then checked: if other has not been assigned a value, or if fitness is less than best_fitness, or if fitness is equal to best_fitness and the current server has a lower available time value than other. If at least one of these is true, then best_fitness is set to fitness, and other is set to the current server.

If best has been assigned a value, then a conditional is checked to see if the current server can run the job or not. If this returns true, the fitness value is calculated and then following two conditionals are run: if fitness is less than best_fitness, or if fitness is equal to best_fitness and the current server's available time is less than best's available time. If either of these are true, then best_fitness is set to fitness and best is set to the current server.

Once the loop finishes, best is returned if it has been assigned to anything, otherwise other is returned.

### Worst-Fit (Jonathan)
Worst-Fit is implemented by iterating over the set of available servers from the `RESC Avail` command, returning the server with the most spare capacity for running the job available immediately, or the server with the most spare capacity available within 10 minutes (a sane threshold chosen as required by spec). If it can't find server meeting those conditions in the set of available servers, it selects the server with the most spare capacity that isn't currently available from the set of all servers.

The step in which the algorithm checks the set of all server is skipped completely by an early function return if either a proper worst-fit or an alternative worst-fit were found in the first step.

![Worst-Fit Flowchart](https://raw.githubusercontent.com/eabrahams/comp335-group-project/cworstfit/docs/worst_fit_flowchart.png)