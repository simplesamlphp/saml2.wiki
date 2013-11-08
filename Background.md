At the 11th of October 2013 [SURFnet](http://www.surfnet.nl) contacted UNINETT(http://www.uninett.no) with the request to open source the SAML2 library, then a part of [SimpleSAMLphp](http://www.simplesamlphp.org) (SSP).

SURFnet has a SAML2 Single Sign On Proxy named [OpenConext EngineBlock](https://github.com/OpenConext/OpenConext-engineblock) (EB) supporting advanced concepts such as license validation, consent, attribute enrichment, attribute release policies, advanced access management, runtime provisioning, advanced caching, 'virtual' identity providers, etc.
In order to accomplish this it based it's proxy on a little known SAML2 Proxy library called [Corto](https://code.google.com/p/corto/) (created by [WAYF](http://www.wayf.dk)). However this library had several disadvantages:
* No longer maintained
* Quirky architecture (array based) with little static guarantees
* Custom XML Encryption and Digital Signature implementation

UNINETT has SimleSAMLphp, an authentication middleware application with a strong focus in SAML2. Much of the functionality for SAML2 was encapsulated in a embedded library, purposefully designed to be released as a separate library at a future date.
In fact lead developer Olav specifically wanted to release this library as part of a SimpleSAMLphp 2.0 release.

When SURFnet went looking for alternatives for Corto it quickly found SSP, though SSPs features did not match the features required of EB, it could use the embedded SAML2 library.
SURFNet extracted the library to GitHub, removed all dependencies on SimpleSAMLphp, introduced Composer to SimpleSAMLphp (in a patch).

UNINETT was concerned over the current code as the library employed two styles of API and was not capable of handling the entire SAML2 spec.
SURFnet had reservations about waiting for a 2.0 when it had an immediate need and wanted to release the library anyway, as a starting point for collaboration.

Finally it was agreed to release the library as part of the next version of both OpenConext and SSP, but with a 0.1.0 version and a disclaimer that the API is due for a large overhaul.