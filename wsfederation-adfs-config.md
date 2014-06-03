We need to add a Relying Party configuration to ADFS so it knows about CAS. Because we do not have metadata, this is a done by manual creation. Only two tabs need to be populates:
###Identifiers tab
![adfs-properties-identifiers-cas.png](ADFS Properties dialog box showing CAS identifiers)
The `Display Name` is for ADFS admin use only, but the  `Reling Partner Identifier` is populated by the `relyingPartyIdentifier` setting in CAS Server's configuration.
###Endpoints tab
![adfs-properties-endpoints-cas.png](ADFS Properties dialog box showing CAS endpoints)
Add a WS-Federation endpoint pointing to your CAS Server's login page.

###Claims
Next we need to add claims that are returned from Active Directory to CAS:
![adfs-attribute-claim-rules-cas.png](ADFS Edit Rules dialog box showing AD attributes being sent to CAS)

This is a view of the same rules in ADFS Claims Language.
![adfs-attribute-claim-lang-cas.png](ADFS Edit Rules dialog box showing AD attributes being sent to CAS in claims language)