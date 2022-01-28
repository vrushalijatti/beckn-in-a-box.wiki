# 1. Recap of Beckn-enabled Networks

A beckn-enabled network comprises of multiple applications taking on the role of 4 specific network actors, who form the demand side, the supply side and the routing infrastructure which enables the transactions among the participants.

The 4 Network actors are:
Beckn Application Platform (BAP):
A Beckn Application Platform (BAP) is a server-side infrastructure which captures consumers’ requests via its UI applications, converts them into Beckn-compliant schemas and APIs at the server side, and fires them at the network.
BAPs initiate transactions and have the flexibility to communicate with multiple networks and integrate the responses from these networks into a bundled shopper experience.

Beckn Provider Platform (BPP)
	Beckn Provider Platform (BPP) is a server-side infrastructure which implements the supply logic and present it in the form of a Provider Catalog. The BPP can be a single provider with a Beckn API implementation or an aggregator of merchants. A BPP can be any organisation that owns, operates or manages an inventory of goods or services.


Beckn Gateway (BG)
Beckn Gateway is part of the routing infrastructure of the beckn-enabled network. BGs are extremely lean and stateless routing servers. The purpose of this infrastructure is to route requests from the BAP to the BPPs, and from the BPPs back to the BAP. The BG takes a request from the BAP, determines to which BPPs the message needs to be forwarded and multicasts the message to them.

Registry
Registry is part of the routing infrastructure which hosts a list of all participant BAPs, BPPs and BGs in a beckn-enabled network. The registry contains details of the network participants, which allows the BG to identify and route search requests to relevant BPPs. It also allows for machine readable policies and agreements that are applicable to all participants registered on the network

For more information, please refer to additional documentation 
