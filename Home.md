# Agnostic Authorization Engine

## Authorization Field

Defines a field name and a list of posible values this field can take.

## Authorization Object

Defines a grouping of Authorization Fields.

## Authorization

Defines an instance of an Authorization Objects. That is to say, defines a list of fields with an assigned value to anyone of them.

## Profile

Defines a grouping of Authorizations.

## User Master Record

Defines a group of authorizations (identified by its hascode). These list is assigned to a userId. When a user gets an assinment profile, its User Master Record is populated with all the Authorizations listed in this Profile.

A## uthorization Group

Defines the top object for the authorization hierarchy. It groups 1 or many Authorization Objects.

# Authorization Context

The Authorization Context is the client side of AAE. Its responsability is to perform the Authorization Check during the access to a protected resource. 

A protected resource is defined by one (or many) Authorization that the user MUST have in its User master Record. 

In case all required authorizations are found in the user master record, the program flow would continue, otherwise, program flow should be broken.


