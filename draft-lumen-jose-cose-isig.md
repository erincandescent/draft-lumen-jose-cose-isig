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
area: "Security"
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
  latest: "https://erincandescent.github.io/draft-lumen-jose-cose-isig/draft-lumen-jose-cose-isig.html"

author:
 -  fullname: Erin Shepherd
    organization: Independent
    email: erin.shepherd@e43.eu

normative:
  RFC7515:
  RFC7516:
  RFC9052:

informative:
  RFC7518:
  RFC7519:
  RFC8392:
  RFC8693:
  RFC9053:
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

This document registers JOSE and COSE header parameters that may be used by the issuer of a JOSE or COSE signed, MACed or encrypted message (typically but not exclusively a JSON Web Token (JWT) or CBOR Web Token (CWT)) to facilitate validation of said messages by the issuer, independently of any method used for validation by any intended recipient(s).

--- middle

# Introduction {#intro}

Signed messages are typically created with a specific audience in mind. For example, {{OpenID.Core}} ID Tokens are JWTs {{RFC7519}} issued for consumption by the requesting client.
Quite often, there is an implicit secondary audience: the issuer itself.
Consider {{RFC8693}}, which provides a mechanism by which a client can exchange an ID Token for some other type of token (such as an access token for a specific resource).

The method used for protecting the token between the issuer and client may not always be sufficient for the issuer.
{{OpenID.Core}} allows clients to request that tokens be protected with a pre-shared symmetric key, or returned as an unsigned JWT from the token endpoint.
In both of these cases, validation of the token's enclosing JWS does not provide the issuer with any assurance of the token's validity.

Even when asymmetric cryptography is used, the issuer may still wish to validate tokens by means other than the JWS or COSE signature.
For example, an issuer may issue ECDSA- or RSA-signed tokens for use by legacy clients, but not wish to accept such messages itself.

This document registers JOSE and COSE header parameters to permit an issuer to perform self validation in an implementation-defined manner.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

Throughout this specification, the term issuer is used to refer to the party producing a JWS {{RFC7515}}, JWE {{RFC7516}} or COSE {{RFC9052}} object, in line with usage in JWT {{RFC7519}} and CWT {{RFC8392}}.
The term recipient is used to refer to any party in recipt of the object other than the issuer.

# Header Parameters

## JOSE {#sec-jose}

Issuers MAY include the `isig` parameter inside the JOSE protected or unprotected header ({{RFC7515}} {{RFC7516}}). The value and type of this parameter are implementation-defined. The issuer MAY use a detached JWS in compact serialization, computed over the payload of the JWS or plaintext of the JWE envelope using a symmetric algorithm (e.g., `HS256` {{RFC7518}}), but is not required to do so.

Issuers MUST NOT list the `isig` header parameter within the `crit` header parameter ({{RFC7515}} {{RFC7516}}).
Recipients other than the issuer MUST ignore any `isig` parameter.

## COSE {#sec-cose}

Issuers MAY include the `isig` parameter (label `TBD`) inside the COSE protected or unprotected header ({{RFC9052}}). The value and type of this parameter are implementation-defined. The issuer MAY use a `COSE_Mac0` {{RFC9052}} over the payload or plaintext of the enclosing COSE structure using a symmetric algorithm (e.g., `HMAC 256/256` {{RFC9053}}), but is not required to do so.

Issuers MUST NOT list the `isig` header parameter within the `crit` header parameter ({{RFC9052}}).
Recipients other than the issuer MUST ignore any `isig` parameter.

# Security Considerations {#security}
Implementations making use of symmetric algorithms for self signature validation MUST ensure that those keys are adequately protected.

Implementations MUST ensure that any fields they rely upon to make security decisions are covered by whichever implementation-defined validation mechanism they choose; in particular, the methods suggested by this specification do not offer protection of information contained within the unprotected *or* protected headers of the JOSE or COSE object to which the self signature has been added.

Implementors might find the general security considerations of {{RFC7515}}, {{RFC7516}} and {{RFC9052}} to be informative.

# IANA Considerations {#iana}

RFC Editor: please replace {{&SELF}} throughout this document with the RFC number assigned to this document, and remove this note.

## JSON Web Signature and Encryption Header Parameter

IANA is requested to add the following entry to the "JSON Web Signature and Encryption Header Parameters" registry {{!IANA.jose_web-signature-encryption-header-parameters}}:

### isig

- Header Parameter Name: "isig"
- Header Parameter Description: Implementation-defined issuer self signature
- Header Parameter Usage Location(s): JWE, JWS
- Change Controller: IETF
- Specification Document(s): {{sec-jose}} of {{&SELF}}

## COSE Header Parameter

IANA is requested to allocate the COSE header parameter defined in {{tbl-new-cose-hdrs}} in the "COSE Header Parameters" registry {{!IANA.cose_header-parameters}}.

| Name | Label | Value Type | Value Registry | Description | Reference |
| `isig` | TBD by IANA | any | - | Issuer Self Signature | {{&SELF}}, {{sec-cose}} |
{: #tbl-new-cose-hdrs align="left" title="New COSE Header Parameter"}


--- back

<!--
# Acknowledgments
{:numbered="false"}

No acknowledgements yet
-->
