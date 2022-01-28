# Overview:
Beckn In a Box (BIAB)  is a modular integration framework that allows any network participant to become beckn-enabled quickly by building or subscribing to simple plug and play modules.
A traditional approach to developing beckn enabled applications involves the participant to study and understand the specifications, define the scope and use cases based on business workflows, implement the protocol APIs and client APIs, and then register to a network. However, this is a process that is time and effort intensive.
To ease the process of developing beckn-enabled applications, Beckn in a box provides a set of modules which can be easily integrated with the participant's applications.
The participants will be able to configure the modules they require based on network role, domain, use cases, etc. and receive an output in the form of SDKs or a complete application which they can deploy.
All modules and applications within beckn in a box are open source.

## BIAB BAP
The Beckn-in-a-box BAP is a demand-side application developed as a Progressive Web Application (PWA). It allows organizations to onboard customers, discover goods and services around their location, place an order and undertake fulfilment and Post-fulfilment workflows.
The BAP is a modular application consisting of 3 layers:
UI layer - Built on Vuestorefront framework, the UI layer provides a clean and simple interface to the end-users of the application.
Client API layer - The client API layer receives the information from the UI layer, performs the required business logic and transmits it to the beckn network. It also interacts with the third layer to receive responses from the network, which is sent to the UI layer and rendered for the customer.
Protocol Layer - The protocol layer is responsible for implementing the Beckn protocol specification APIs. It receives the callback responses from the network and stores it in a database, which is accessed by the client layer.
