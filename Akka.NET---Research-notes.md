# Building Concurrent Applications with the Actor Model in Akka.NET

### Why use Actor Models
  - No manual thread management
  - Higher abstraction level
  - Scale up
  - Scale out
  - Fault Tolerance & Handling
  - Command Single Arthitecture
  

### Classes of Applications 

#### Transactional
  - Financial
  - Social Media?
  - Telecom
  - Gambling

#### Batch 
  - Divide workload between actors

#### General Service
  - REST / SOAP
  - System Integration


#### Communications
   - Chat
   - Real-time notifications

#### Traffic Management
 - Road traffic flow
 - Asset management

#### Numeric Processing 
 - BI
 - Data mining


## Reactive Manifesto - Akka.NET aims to meet these needs
   
 - Message driven 
 	- Asynchronous message passing
 	- Loose coupling
 	- Location transparency
 - Resilient
    - Failures contained
    - Isolation of components
    - Recovery
 - Elastic
    - Varying workloads
    - React to workload changes
    - Scalable
 - Responsive
    - Consistent response times regardless of workload 
    - Respond in a timely fashion, regardless of load


 ## Key features of Akka.NET
  - Simple Concurrency
  - Simple Distribution
  - High Performance
  - Resilient

 ## Actors & Messages
 - Actor is a worker of sorts
 - Actors communicate with messages
 - Actor ==> Building-block of the system
 - Each actor should perform a single well-defined task


 ### What can an Actor do?
  - Receive & react to messages
  - Create more actors
  - Send messages to other actors
  - Change its behavior for processing the next message
  - Process one message at a time


 ### Messages
  - POCO class
  - Actors can change state when responding to messages
  - Message instances are immutable
  - Passing a message is asynchronous
  - "A message is an item of data that is sent to a specific destination... In a message-driven system, addressable recipients await the arrival of messages and react to them, otherwise lyling dormant."  - Reactive Manifesto
  - Location Transparency

  

















