---
title: "Issuer Self Signatures for JOSE and COSE"
abbrev: "JOSE/COSE Issuer Self Signatures"
category: info

docname: draft-lumen-jose-cose-isig-latest
submissiontype: independent
# number:
date: 2026-12-03
# consensus: true
v: 3
area: SEC
workgroup: "Javascript Object Signing and Encryption"
keyword:
 - COSE
 - JOSE
 - PQC
 - Signature
 - MAC

venue:
  group: "Javascript Object Signing and Encryption"
  type: "Working Group"
  mail: "jose@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/jose/"
  github: "erincandescent/draft-lumen-jose-cose-isig"
  latest: "https://erincandescent.github.io/raft-lumen-jose-cose-isig/raft-lumen-jose-cose-isig.html"

author:
 -  fullname: Erin Shepherd
    organization: Independent
    email: erin.shepherd@e43.eu

normative:
  RFC7515:
  RFC7516:
  RFC9052:

informative:
  RFC8693:
  OpenID.Core:
    target: https://openid.net/specs/openid-connect-core-1_0.html
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    date: 2023-12-15
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
      - name: Breno de Medeiros
      - name: Chuck Mortimore

entity:
  SELF: "RFCthis"

--- abstract

This document registers JOSE and COSE header parameters that may be used by the producer of a JOSE or COSE signed, MACed or encrypted message (typically but not exclusively a JWT or CWT) to facilitate validation of said tokens by the producer, independently of any method used for validation by any intended recipient(s).

--- middle

# Introduction {#intro}

Signed messages are typically created with a specific audience in mind. For example, {{OpenID.Core}} ID Tokens are issued for consumption by the requesting client. 
Quite often, there is an implicit associated secondary audience: the issuer themselves. 
For example, {{RFC8693}} provides a mechanism by which a client could exchange an ID token for some other type of token (such as an access token for a specific resource).

The method used for protecting the token between the issuer and client may not always be sufficient for the issuer.
{{OpenID.Core}} allows clients to request that tokens be protected with a pre-shared symmetric key, or returned as an unsigned JWT from the token endpoint. 
In both of these cases, validation of the token's enclosing JWS does not provide the issuer with any assurance of the token's validity.

Even when asymmetric cryptography is used, the issuer may still wish to validate tokens by means other than the JWS or CWS signature. 
For example, an issuer may issue ECDSA or RSA signed tokens for use by legacy clients, but not wish to accept such tokens itself. 

This document registers JOSE and COSE header fields to permit an issuer to perform self validation in an implementation-defined manner.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Header Parameters

## JOSE {#sec-jose}

Issuers MAY include `isig` parameter inside the JOSE protected or unprotected header. The value and type of this parameter is implementation defined. The implementation MAY use a detached JWS in compact serialization, signed over the body of the enclosing JWS or JWE envelope using a symmetric algorithm (e.g. `HS256`), but is not required to do so.

Recipients other than the issuer MUST ignore any `isig` parameter. 

## COSE {#sec-cose}

Issuers MAY include the `isig` parameter (label `TBD`) inside the COSE protected or unprotected header. The value and type of this parameter is implementation defined. The implementation MAY use a `COSE_Mac0` over the body of the enclosing COSE structure using a symmetric algorithm (e.g. `HMAC 256/256`), but is not required to do so.

Recipients other than the issuer MUST ignore any `isig` parameter. 

# Security Considerations {#security}

Issuers using this specification MUST ensure that the mechanism used meets their security goals. 
Implementations MUST NOT use weak algorithms such as HMAC-SHA1. 
Implementations MUST ensure that any fields they rely upon to make security decisions are covered by whichever implementation-defined validation mechanism they choose. 
In particular, implementations using the methods suggested by this specification MUST NOT rely on information from the JOSE & COSE unprotected _and_ protected headers of the object to which the self signature has been added, as these mechanisms do not validate those fields.

Implementations may find the general security considerations of {{RFC7515}}, {{RFC7516}} and {{RFC9052}} to be informative. 


# IANA Considerations {#iana}

## JSON Web Signature and Encryption Header Parameters

The following entry is added to the IANA "JSON Web Signature and Encryption Header Parameters" registry {{!IANA.jose_web-signature-encryption-header-parameters}}:

### isig

- Header Parameter Name: "isig"
- Header Parameter Description: Implementation-defined issuer self signature
- Header Parameter Usage Location(s): JWE, JWS
- Change Controller: IETF
- Specification Document(s): {{sec-jose}} of {{&SELF}}

## COSE Header Parameters

IANA is requested to allocate the COSE header parameter defined in {{tbl-new-cose-hdrs}} in the "COSE Header Parameters" registry {{!IANA.cose_header-parameters}}.

| Name | Label | Value Type | Value Registry | Description | Reference |
| `isig` | TBD | any | - | Issuer Self Signature | {{&SELF}}, {{sec-cose}} |
{: #tbl-new-cose-hdrs align="left" title="New COSE Header Parameters"}


--- back

<!--
# Acknowledgments
{:numbered="false"}

No acknowledgements yet
-->
