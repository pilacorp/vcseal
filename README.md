# VCSeal

VCSeal is an open-source module that adds two functions to existing systems for issuing and verifying digital credentials. It links an issuer's Decentralized Identifier (DID) to a digital certificate from a Trust Service Provider and timestamps signed credentials through a Time Stamping Authority (TSA).

As issuers use different identity systems, verifiers may struggle to identify issuers, especially across borders or after the signing certificate expires. To solve this, issuers choose one of three methods: sign the credential with the certificate's private key, sign a file linking the DID and certificate with both keys or add the certificate's public key to the DID document and sign with the private key. Right after signing, they request a timestamp from a TSA of their choice.

Verifiers can check who issued a credential, since when it has existed and whether it has been altered, even years later. Aligned with eIDAS and ETSI standards, VCSeal can be used in the EU, Vietnam and beyond.

![VCSeal system architecture](docs/system-architecture.svg)
