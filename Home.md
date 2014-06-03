Welcome to the cas-adfs-integration wiki!

This project is a super project documenting multiple ways to integrate Apereo/Jasig CAS Server and Microsoft's ADFS.

## [[cas-server-support-wsfederation]]
This method of integrating CAS Server and ADFS delegates user authentication from CAS Server to ADFS. This is accomplished by making CAS Server a WS-Federation client. Claims released from ADFS are made available as attributes to CAS Server, and by extension CAS Clients.

## [ADFS CASification](adfs-casification)
This method of integrating CAS Server and ADFS delegates user authentication from ADFS to CAS server by CASifying ADFS. This method requires that the CAS Server supports the ClearPass protocol.

