# OSI Model Overview

# A better way to remember the OSI model

# Please do not throw sausage pizza away

**Application Layer**

- The application layer provides network services to the applications of the user.
- It differs from the othe layers because, it does not provide services to any other OSI layer.
- It establishes the availability of the intended communication partners.
- It then synchronizes and establishes the agreement on procedures for error recoverya adn control of the data integrity.

**Presentation layer**

- This layer ensures that the data sent by one system is readable by the system that recieves it.
- This layer can translate between different or multiple data fomats using a common format.

**Session layer**

- This layer establishes, manages and terminates sessions between two hosts.
- This layer synchronizes dialog between presentaion layers between two hosts and manages the data exchange.
- It also offers efficient data transfer, Class of service(CoS).

**Transport layer**

- Transport layer uses either the TCP or UDP transportation protocols and port numbers to transfer data.
- It reassembles data fot individual connections between the end devices.
- it breaks down the larger files into smaller ones to reduce the loss of data while transmission.
- TCP is used for reliablity where data loss is not acceptable.
- UDP is used where speed is important over reilability.
- Port number is used to distinguish between the end devices using the same services.

**Network layer**

- The network layer provides connectivity between two host systems that may be located on geographically seperated networks.
- The network layer is the layer that manages the connectivity of the hosts by provuiding logical addressing.
- The most important information used in the this layer are the source and the destination IP addresses.

**Data-link layer**

- The data link layer determines the how data is formatted for transmission and how access to the physical layer is controlled.
- It also typically includes error detection and correction to ensure a reliable delivery of data.
- The most important information in the data link layer is the source and destination layer 2 addresses. 

**Physical layer**

- The physical layer concerns the physical components of the network, eg: Cables used in the netwok.
- The physical link enables bit transmission between the devices.
- It defines the specifications needed for  activating, maintaining, and deactivating the physical link between end devices.
- For example the voltage levels,physical data rates, maximum transmission distances, physical connectors etc..
