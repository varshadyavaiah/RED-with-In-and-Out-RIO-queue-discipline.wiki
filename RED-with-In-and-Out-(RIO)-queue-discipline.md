
Welcome to the RED-with-In-and-Out-RIO-queue-discipline wiki!

## Project Overview
1.**Project** : Implementation of RIO in ns3

2.**Students** : Varsha D, Matthew George  Kallarackal, Anjan Kumar.

3.**Mentors** : Mohit P Tahiliani

4.**Project Code** : [RIO Code](https://github.com/varshadyavaiah/RED-with-In-and-Out-RIO-queue-discipline)

5.**Reference** : Explicit Allocation of Best-Effort Packet Delivery Service ([pdf](https://groups.csail.mit.edu/ana/Publications/PubPDFs/Explicit%20allocation%20of%20best-effort%20packet%20delivery%20service.pdf))

6.**About Us** : All three are pursuing B.Tech in Computer Science from National Institute of Technology Karnataka, Surathkal, India.
## Overview of RED with In and Out

RED with In and Out or simply "RIO" is an active queue management technique in which packets are categorized into In or Out packets and two different RED algorithms are run on each type of the packet with different set of parameters. The parameters are set in such a way that in times of congestion Out packets are favored over In packets for dropping. A Differentiated Services Code Point (DSCP) is used to decide whether a packet as In or Out. 

## Weekly Progress

### Week 1 (27th February to 5th March)

 Went through the Internet draft  "An Approach to Service Allocation in the Internet"([pdf](https://tools.ietf.org/html/draft-clark-diff-svc-alloc-00
)) and made a document summarizing it.

### Week 2 (6th March to 12th March)

 Installed ns2.
 
 Went through the ns-2 Implementation of RED
 
### Week 3 (13th March to 19th March)
 Read the paper "Explicit Allocation of Best-Effort Packet Delivery Service" by D. Clark, the author of the Internet Draft
 
 Made a document from the above paper specific to the RIO algorithm including the pseudo code and shared with the mentor
 
 Installed Development version of ns3 using bake.
 
 Went through the implementation of RIO in ns2

### Week 4 (20th March to 26th March)
 
 Went through the ns-3 implementation of RED

 Added header file rio-queue-disc.h

 Added rio-queue-disc.cc   

 variables that are specific to RIO are added in the header file.

### Week 5 (27th March to 2nd April)


### Week 6 (3rd April to 9th April)

### Week 7 (10 April to 16th April)

added rio-test-suite 

met mentors to prepare plan to implement InOrout method.

Mentors suggested to implement InorOut method using DSCP field instead of moving avg method suggested in the paper.

Implemented In or Out method.









