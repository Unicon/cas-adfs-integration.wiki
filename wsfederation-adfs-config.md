We need to add a Relying Party configuration to ADFS so it knows about CAS. Because we do not have metadata, this is a done by manual creation. Only two tabs need to be populated:

### Identifiers tab

![ADFS Properties dialog box showing CAS identifiers](adfs-properties-identifiers-cas.png)
The `Display Name` is for ADFS admin use only, but the  `Reling Partner Identifier` is populated by the `relyingPartyIdentifier` setting in CAS Server's configuration.
###Endpoints tab
![ADFS Properties dialog box showing CAS endpoints](adfs-properties-endpoints-cas.png)
Add a WS-Federation endpoint pointing to your CAS Server's login page.

### Claims

Next we need to add claims that are returned from Active Directory to CAS:
![ADFS Edit Rules dialog box showing AD attributes being sent to CAS](adfs-attribute-claim-rules-cas.png)

This is a view of the same rules in ADFS Claims Language.
![ADFS Edit Rules dialog box showing AD attributes being sent to CAS in claims language](adfs-attribute-claim-lang-cas.png)