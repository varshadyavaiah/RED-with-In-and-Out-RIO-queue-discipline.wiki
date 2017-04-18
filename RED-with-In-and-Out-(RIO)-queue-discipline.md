

## Project Overview
1.**Project** : Implementation of RIO in ns3

2.**Students** : Varsha D, Matthew George  Kallarackal, Anjan Kumar.

3.**Mentors** : Mohit P Tahiliani

4.**Project Code** : [RIO Code](https://github.com/varshadyavaiah/RED-with-In-and-Out-RIO-queue-discipline)

5.**Reference** : Explicit Allocation of Best-Effort Packet Delivery Service ([pdf](https://groups.csail.mit.edu/ana/Publications/PubPDFs/Explicit%20allocation%20of%20best-effort%20packet%20delivery%20service.pdf))

6.**About Us** : All three are pursuing B.Tech in Computer Science from National Institute of Technology Karnataka, Surathkal, India.
## Overview of RED with In and Out

RED with In and Out or simply "RIO" is an active queue management technique in which packets are categorized into In or Out packets and two RED algorithms with different parameters are run on each type of the packet. The parameters are set in such a way that in times of congestion In packets are favoured over Out packets. A Differentiated Services Code Point type (DSCP) is used to decide whether a packet as In or Out. 

## Weekly Progress

### Week 1 (27th February to 5th March)

*  Went through the Internet draft  "An Approach to Service Allocation in the Internet"([pdf](https://tools.ietf.org/html/draft-clark-diff-svc-alloc-00 )) and made a document summarizing it.

### Week 2 (6th March to 12th March)

 *  Went through the ns-2 Implementation of RED
 
### Week 3 (13th March to 19th March)
 * Read the paper "Explicit Allocation of Best-Effort Packet Delivery Service" by D. Clark, the author of the Internet Draft
 
 * Made a document from the above paper specific to the RIO algorithm including the pseudo code and shared with the mentor
 
 * Installed Development version of ns3 using bake.
 
 * Went through the implementation of RIO in ns2

### Week 4 (20th March to 26th March)
 
 * Went through the ns-3 implementation of RED

 * Added header file rio-queue-disc.h
 
 * Variables that are specific to RIO added in the header file.

### Week 5 (27th March to 2nd April)
 
 * Started Implementing the ns-3 RIO code(rio-queue-disc.cc)
 
 * Met with Mentor to clear related doubts.

### Week 6 (3rd April to 9th April)

 * Finished Implementation of the rio-queue-disc.cc file
 
### Week 7 (10 April to 18th April)

 * Met mentors to make changes to InOrout method.

 * Tried to classify as In or Out using avg method as suggested in the paper

* Mentors suggested to implement InorOut method using DSCP field instead of moving avg method suggested in the paper. 

 * Implemented In or Out method using DSCP

 * Cleaned up the code, cleared some bugs.

 * Added rio-test-suite, with 4 test cases 

 * Added rio-example.cc, an example file

 * Added rio.rst

 * Tried to set DSCP type in packet header in test suite (Not working)

 * Tried to enable ECN for IN packets in test suite (Not working)














