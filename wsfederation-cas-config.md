The steps to enable the cas-server-support-wsfederation module functionality include:

1. Enable the dependency.
1. Configure the module.
1. Modify the deployerConfigContext.xml.
1. Change the Spring Webflow.
1. Handle CAS Logout (optional).

### 1. Enabling the dependency 
Enabling the cas-server-support-wsfederation module is as easy as adding the following snippet to your pom.xml's dependency list.

```
		<!-- ADFS Integration -->
		<dependency>
			<groupId>net.unicon.cas</groupId>
			<artifactId>cas-server-support-wsfederation</artifactId>
			<version>1.0.0</version>
			<scope>compile</scope>
		</dependency>
```

### 2. Configure the Module
Add the configuration bean(s) to the Spring context. An easy way to do this is to add the following context to a file in the WEB-INF/spring-configuration directory:
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd">

    <description>
        This configures the WS-Federation support module.
    </description>

    <bean id="wsFederationAction" class="net.unicon.cas.support.wsfederation.web.flow.WsFederationAction">
        <property name="centralAuthenticationService" ref="centralAuthenticationService" />
        <property name="configuration" ref="wsFedConfig" />
    </bean>

    <bean id="wsFedConfig" class="net.unicon.cas.support.wsfederation.WsFederationConfiguration">
        <!-- 
         identityProviderIdentifier: the identifer for the ADFS server
         identityProviderUrl: the login url for ADFS
         identityAttribute: the name of the attribute/assertion returned by ADFS that contains the principal's username.
         relyingPartyIdentifier: the identifier of the CAS Server as it has been configured in ADFS.
         tolerance: (optional) the amount of drift to allow when validating the timestamp on the token. Default: 10000 (ms)
         attributeMutator: (optional) a class (defined by you) that can modify the attributes/assertions returned by the ADFS server
         signingCertificateFiles: ADFS's signing certificate used to validate the token/assertions issued by ADFS.
         -->

        <property name="identityProviderIdentifier" value="http://adfs.example.org/adfs/services/trust" />
        <property name="identityProviderUrl" value="https://adfs.example.org/adfs/ls/" />
        <property name="identityAttribute" value="upn" />
        <property name="relyingPartyIdentifier" value="urn:federation:cas" />
        <property name="tolerance" value="60000" />
        <property name="attributeMutator">
            <bean class="org.example.cas.support.wsfederation.WsFedAttributeMutatorImpl" />
        </property>
        <property name="signingCertificateFiles">
            <list>
                <value>file:/etc/cas/signing.cer</value>
            </list>
        </property>
    </bean>
</beans>
```
The `identityProviderIdentifier` property is the identifier found in ADFS.
![ADFS Server Properties Dialog](adfs-server-properties.png)

The identityProviderUrl property is the ADFS login url. Generally the url will end in `/adfs/ls/.

The `identityAttribute` is the claim from ADFS that should be used as the user's identifier. `upn` or `sAMAccountName` are too good candidates. 

The `relyingPartyIdentifier` property is a unique identifier that will be set in the ADFS configuration.

The `tolerance` property gives so some slack dealing with time-drift between the ADFS Server and the CAS Server. 

The `attributeMutator` properties identifies a bean that can be used to manipulate claims coming from ADFS but before they are inserted into the CAS user principal. This can include renaming claims. More info can be found at [[wsfederation-claims-manipulation]].

The `signingCertificateFiles` property identifies Spring Resource(s) that point to ADFS's signing certificates. These are used verify the WS Federation token that is returned by ADFS. These can be viewed and exported from:
![ADFS Certificate display](adfs-certificates.png)

### 3. Modify the deployerConfigContext.xml
We need to add the `WSFederationAuthenticationMetaDataPopulator` to the `authenticationMetaDataPopulator` property's list so that attributes are passed through from ADFS:
```
		<property name="authenticationMetaDataPopulators">
		   <list>
               <bean class="net.unicon.cas.support.wsfederation.authentication.WsFederationAuthenticationMetaDataPopulator" />

               <!--
		       <bean class="org.jasig.cas.extension.clearpass.CacheCredentialsMetaDataPopulator">
		         <constructor-arg index="0" ref="credentialsCache" />
		       </bean>
                -->
		   </list>
		</property>
```

Next, we need to add the `WsFederationCredentialsToPrincipalResolver` class to the `credentialsToPrincipalResolvers` property's list:
```
<property name="credentialsToPrincipalResolvers">
			<list>
                <bean class="net.unicon.cas.support.wsfederation.authentication.principal.WsFederationCredentialsToPrincipalResolver">
                    <property name="configuration" ref="wsFedConfig" />
                </bean>
<!-- The other beans in here may vary upon local customization. -->
				<bean class="org.jasig.cas.authentication.principal.UsernamePasswordCredentialsToPrincipalResolver" >

					<property name="attributeRepository" ref="attributeRepository" />
				</bean>
				<bean		class="org.jasig.cas.authentication.principal.HttpBasedServiceCredentialsToPrincipalResolver" />
			</list>
		</property>
```
We also need to add the `WsFederationAuthenticationHandler` class to the `authenticationHandlers` property's list:
```
		<property name="authenticationHandlers">
			<list>
				<bean class="net.unicon.cas.support.wsfederation.authentication.handler.support.WsFederationAuthenticationHandler" />
<!-- The other beans in here may vary upon local customization. -->
			    <bean class="org.jasig.cas.authentication.handler.support.HttpBasedServiceCredentialsAuthenticationHandler"
					p:httpClient-ref="httpClient" />
			</list>
		</property>
```

### 4. Change the Spring Webflow
The login Spring Webflow needs to adjusted to route to ADFS.

This snippet should be added before the first `<decision-state>` element:
```
<!--WS-Federation Addition>
<action-state id="wsFederationAction">
  <evaluate expression="wsFederationAction" />
  <transition on="success" to="sendTicketGrantingTicket" />
  <transition on="error" to="ticketGrantingTicketExistsCheck" />
</action-state>
<view-state id="WsFederationRedirect" view="externalRedirect:${flowScope.WsFederationIdentityProviderUrl}"/>
```
This checks to see if we have a returning WS Federation request and handles it as necessary, otherwise we route through the normal flows.

Next, we need to redirect to ADFS instead of displaying the CAS Login view. This accomplished by adjusting the `generateLoginTicket` state. This is a modified snippet:
```
<action-state id="generateLoginTicket">
    <evaluate expression="generateLoginTicketAction.generate(flowRequestContext)" />
	<transition on="generated" to="WsFederationRedirect" /> <!--Redirect to ADFS instead of showing the login form -->
</action-state>
```
Finally, we need to have a Attribute Repository that defines the attributes being sent from ADFS:
```
<bean id="attributeRepository"		class="org.jasig.services.persondir.support.StubPersonAttributeDao">
                <!-- The attributes that are being made available must be listed here. -->
		<property name="backingMap">
			<map>
				<entry key="FirstName" value="" />
				<entry key="LastName" value="" />
				<entry key="Email" value="" />
                <entry key="Telephone" value="" />
				<entry key="Groups" value="" />
				<entry key="UserType" value="" />
                <entry key="UDC_IDENTIFIER" value="" />
			</map>
		</property>
	</bean>
```

### 5. Handle CAS Logout
An optional step, it is recommended that the casLogoutView.jsp be replace to redirect to ADFS's logout page.

Place this snippet in the `WEB-INF/view/jsp/default/ui/casLogoutView.jsp` file:
```
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<c:redirect url="https://adfs.example.org/adfs/ls/?wa=wsignout1.0"/>
```

Now you should be able to run `mvn clean package` to create the new `cas.war` file.