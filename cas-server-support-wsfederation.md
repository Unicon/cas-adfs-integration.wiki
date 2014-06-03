The cas-server-support-wsfederation module is an add-on to CAS Server that integrates CAS Server and ADFS by delegating user authentication from CAS Server to ADFS. This is accomplished by making CAS Server a WS-Federation client. Claims released from ADFS are made available as attributes to CAS Server, and by extension CAS Clients.

This method as the advantage (or disadvantage) that federated users have the potential to participate as user of CAS Clients. As CAS Server doesn't manage user authorization, care must be given to ensure that CAS Clients protect resources from unknown users. Most applications do, but some applications do not handle the state that a user is authenticated but not in its databases well.

There are essentially 3 steps to configuring this module:
1. [Configure CAS Server](wsfederation-cas-config).
1. [Configure ADFS Server](wsfederation-adfs-config).
1. [Enabling claims manipulation for CAS consumption](wsfederation-claims-manipulation). 