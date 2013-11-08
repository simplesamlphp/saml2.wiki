# Coding Standard: PSR-0, PSR-1, PSR-2.
Proposed by: Boy Baukema, SURFnet
Resolution: Approved

Boy: Using well established coding standards makes interaction
Olav: Switching does incur a moment in history where 'everything changed'.

# Requirements
Proposed By: Boy Baukema, SURFnet and Olav Morken, UNINETT

Olav:
- Relatively low-level classes to parse and generate the XML. Something
  like what you can find in SAML2/XML/.
- Helper-classes for the SAML 2.0 bindings.
- Helper-classes for implementing a SAML 2.0 SP and IdP.

Boy:
- XML marshalling / unmarshalling.
- Object model with static guarantees (so I can do $response->getAssertion(0)->getIssuer() ).
- XML DSig / Enc helpers (never having to touch signature verification for instance)
- Ideally: a large amount of configuration freedom (preferably using Dependency Injection or a similar technique).

# Subclassing IdP or SP objects
Proposed by: Olav Morken, UNINETT

Olav:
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
Boy: I don't think a SP or IdP class will ever work for us. We're hosting a proxy with is a little bit of both (SP and IdP) and a lot of magic in between :-).
In fact I believe you can't model all the behaviour required for an SP or IdP in a single class, what makes an SP / IdP or Proxy is the behaviour (like does it do metadata refresh?), it is much more a system than a single class.
Also it's way too easy to break LSP with such high level classes. I'd much rather favour composition over inheritance and have a lot of classes that have a single responsibility (like verifying the NotBefore and NotAfters).

# Should mirror the SAML2 spec
Proposed by: Olav Morken, UNINETT

Olav: Creating an Assertion with attributes with a different NameIDFormat should be possible.
Pieter, SURFnet: Not really a requirement for us, as most SAML2 software doesn't support this.

# Rewrite
Proposed by: Olav Morken, UNINETT
Resolution: 

# Favor Exceptions over assertions
Proposed by: Boy Baukema, SURFnet

Boy: When something unexpected happens on production (like a method is given an array where it expected a string) we want to know. The overhead is negligible.
Olav: I'm not against that change. I would however wait with it for a bit :)