# Requirements

UNINETT:
- Relatively low-level classes to parse and generate the XML. Something
  like what you can find in SAML2/XML/.
- Helper-classes for the SAML 2.0 bindings.
- Helper-classes for implementing a SAML 2.0 SP and IdP.

SURFnet:
- XML marshalling / unmarshalling.
- Object model with static guarantees (so I can do $response->getAssertion(0)->getIssuer() ).
- XML DSig / Enc helpers (never having to touch signature verification for instance)
- Ideally: a large amount of configuration freedom (preferably using Dependency Injection or a similar technique).

# Subclassing IdP or SP objects
Proposed by: UNINETT

```php
    // Class implementation
    class MyIdP extends BasicIdP {

        protected function processAuthnRequest(..._AuthnRequest $request) {
            $response = $this->buildSimpleAuthnResponse($request);
            // Add our response data here. Then send it:
            $this->sendAuthnResponse($response);
        }

        // Other functions to process other message types.
    }

    // Some PHP handler script somewhere.
    $idp = new MyIdP();
    $idp->processMessage();
```

# Should mirror the SAML2 spec
Proposed by: Olav Morken, UNINETT

Creating an Assertion with attributes with a different NameIDFormat should be possible.

# Rewrite
Proposed by: Olav Morken, UNINETT
Resolution: 

# Release current library, maintaining BackWard Compatibility
Proposed by:

# Coding Standard: PSR-0, PSR-1, PSR-2.
Proposed by: Boy Baukema, SURFnet
Resolution: Approved

SURFnet: Using well established coding standards 
UNINETT: Switching does incur 