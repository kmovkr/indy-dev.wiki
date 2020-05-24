
# Source  
https://medium.com/@kctheservant/exploring-hyperledger-indy-through-indy-dev-example-10075d2547ae

```
INFO:__main__:Getting started -> started
INFO:__main__:Open Pool Ledger: pool1
INFO:__main__:==============================
INFO:__main__:=== Getting Trust Anchor credentials for Faber, Acme, Thrift and Government  ==
INFO:__main__:------------------------------
INFO:__main__:"Sovrin Steward" -> Create wallet
INFO:__main__:"Sovrin Steward" -> Create and store in Wallet DID from seed
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Government Onboarding  ==
INFO:__main__:------------------------------
INFO:__main__:"Sovrin Steward" -> Create and store in Wallet "Sovrin Steward Government" DID
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Sovrin Steward Government" DID
INFO:__main__:"Sovrin Steward" -> Send connection request to Government with "Sovrin Steward Government" DID and nonce
INFO:__main__:"Government" -> Create wallet
INFO:__main__:"Government" -> Create and store in Wallet "Government Sovrin Steward" DID
INFO:__main__:"Government" -> Get key for did from "Sovrin Steward" connection request
INFO:__main__:"Government" -> Anoncrypt connection response for "Sovrin Steward" with "Government Sovrin Steward" DID, verkey and nonce
INFO:__main__:"Government" -> Send anoncrypted connection response to "Sovrin Steward"
INFO:__main__:"Sovrin Steward" -> Anondecrypt connection response from "Government"
INFO:__main__:"Sovrin Steward" -> Authenticates "Government" by comparision of Nonce
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Government Sovrin Steward" DID
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Government getting Verinym  ==
INFO:__main__:------------------------------
INFO:__main__:"Government" -> Create and store in Wallet "Government" new DID
INFO:__main__:"Government" -> Authcrypt "Government DID info" for "Sovrin Steward"
INFO:__main__:"Government" -> Send authcrypted "Government DID info" to Sovrin Steward
INFO:__main__:"Sovrin Steward" -> Authdecrypted "Government DID info" from Government
INFO:__main__:"Sovrin Steward" -> Authenticate Government by comparision of Verkeys
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Government DID" with TRUST_ANCHOR Role
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Faber Onboarding  ==
INFO:__main__:------------------------------
INFO:__main__:"Sovrin Steward" -> Create and store in Wallet "Sovrin Steward Faber" DID
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Sovrin Steward Faber" DID
INFO:__main__:"Sovrin Steward" -> Send connection request to Faber with "Sovrin Steward Faber" DID and nonce
INFO:__main__:"Faber" -> Create wallet
INFO:__main__:"Faber" -> Create and store in Wallet "Faber Sovrin Steward" DID
INFO:__main__:"Faber" -> Get key for did from "Sovrin Steward" connection request
INFO:__main__:"Faber" -> Anoncrypt connection response for "Sovrin Steward" with "Faber Sovrin Steward" DID, verkey and nonce
INFO:__main__:"Faber" -> Send anoncrypted connection response to "Sovrin Steward"
INFO:__main__:"Sovrin Steward" -> Anondecrypt connection response from "Faber"
INFO:__main__:"Sovrin Steward" -> Authenticates "Faber" by comparision of Nonce
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Faber Sovrin Steward" DID
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Faber getting Verinym  ==
INFO:__main__:------------------------------
INFO:__main__:"Faber" -> Create and store in Wallet "Faber" new DID
INFO:__main__:"Faber" -> Authcrypt "Faber DID info" for "Sovrin Steward"
INFO:__main__:"Faber" -> Send authcrypted "Faber DID info" to Sovrin Steward
INFO:__main__:"Sovrin Steward" -> Authdecrypted "Faber DID info" from Faber
INFO:__main__:"Sovrin Steward" -> Authenticate Faber by comparision of Verkeys
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Faber DID" with TRUST_ANCHOR Role
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Acme Onboarding  ==
INFO:__main__:------------------------------
INFO:__main__:"Sovrin Steward" -> Create and store in Wallet "Sovrin Steward Acme" DID
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Sovrin Steward Acme" DID
INFO:__main__:"Sovrin Steward" -> Send connection request to Acme with "Sovrin Steward Acme" DID and nonce
INFO:__main__:"Acme" -> Create wallet
INFO:__main__:"Acme" -> Create and store in Wallet "Acme Sovrin Steward" DID
INFO:__main__:"Acme" -> Get key for did from "Sovrin Steward" connection request
INFO:__main__:"Acme" -> Anoncrypt connection response for "Sovrin Steward" with "Acme Sovrin Steward" DID, verkey and nonce
INFO:__main__:"Acme" -> Send anoncrypted connection response to "Sovrin Steward"
INFO:__main__:"Sovrin Steward" -> Anondecrypt connection response from "Acme"
INFO:__main__:"Sovrin Steward" -> Authenticates "Acme" by comparision of Nonce
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Acme Sovrin Steward" DID
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Acme getting Verinym  ==
INFO:__main__:------------------------------
INFO:__main__:"Acme" -> Create and store in Wallet "Acme" new DID
INFO:__main__:"Acme" -> Authcrypt "Acme DID info" for "Sovrin Steward"
INFO:__main__:"Acme" -> Send authcrypted "Acme DID info" to Sovrin Steward
INFO:__main__:"Sovrin Steward" -> Authdecrypted "Acme DID info" from Acme
INFO:__main__:"Sovrin Steward" -> Authenticate Acme by comparision of Verkeys
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Acme DID" with TRUST_ANCHOR Role
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Thrift Onboarding  ==
INFO:__main__:------------------------------
INFO:__main__:"Sovrin Steward" -> Create and store in Wallet "Sovrin Steward Thrift" DID
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Sovrin Steward Thrift" DID
INFO:__main__:"Sovrin Steward" -> Send connection request to Thrift with "Sovrin Steward Thrift" DID and nonce
INFO:__main__:"Thrift" -> Create wallet
INFO:__main__:"Thrift" -> Create and store in Wallet "Thrift Sovrin Steward" DID
INFO:__main__:"Thrift" -> Get key for did from "Sovrin Steward" connection request
INFO:__main__:"Thrift" -> Anoncrypt connection response for "Sovrin Steward" with "Thrift Sovrin Steward" DID, verkey and nonce
INFO:__main__:"Thrift" -> Send anoncrypted connection response to "Sovrin Steward"
INFO:__main__:"Sovrin Steward" -> Anondecrypt connection response from "Thrift"
INFO:__main__:"Sovrin Steward" -> Authenticates "Thrift" by comparision of Nonce
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Thrift Sovrin Steward" DID
INFO:__main__:==============================
INFO:__main__:== Getting Trust Anchor credentials - Thrift getting Verinym  ==
INFO:__main__:------------------------------
INFO:__main__:"Thrift" -> Create and store in Wallet "Thrift" new DID
INFO:__main__:"Thrift" -> Authcrypt "Thrift DID info" for "Sovrin Steward"
INFO:__main__:"Thrift" -> Send authcrypted "Thrift DID info" to Sovrin Steward
INFO:__main__:"Sovrin Steward" -> Authdecrypted "Thrift DID info" from Thrift
INFO:__main__:"Sovrin Steward" -> Authenticate Thrift by comparision of Verkeys
INFO:__main__:"Sovrin Steward" -> Send Nym to Ledger for "Thrift DID" with TRUST_ANCHOR Role
INFO:__main__:==============================
INFO:__main__:=== Credential Schemas Setup ==
INFO:__main__:------------------------------
INFO:__main__:"Government" -> Create "Job-Certificate" Schema
INFO:__main__:"Government" -> Send "Job-Certificate" Schema to Ledger
INFO:__main__:"Government" -> Create "Transcript" Schema
INFO:__main__:"Government" -> Send "Transcript" Schema to Ledger
INFO:__main__:==============================
INFO:__main__:=== Faber Credential Definition Setup ==
INFO:__main__:------------------------------
INFO:__main__:"Faber" -> Get "Transcript" Schema from Ledger
INFO:__main__:"Faber" -> Create and store in Wallet "Faber Transcript" Credential Definition
INFO:__main__:"Faber" -> Send  "Faber Transcript" Credential Definition to Ledger
INFO:__main__:==============================
INFO:__main__:=== Acme Credential Definition Setup ==
INFO:__main__:------------------------------
INFO:__main__:"Acme" -> Get from Ledger "Job-Certificate" Schema
INFO:__main__:"Acme" -> Create and store in Wallet "Acme Job-Certificate" Credential Definition
INFO:__main__:"Acme" -> Send "Acme Job-Certificate" Credential Definition to Ledger
INFO:__main__:==============================
INFO:__main__:=== Getting Transcript with Faber ==
INFO:__main__:==============================
INFO:__main__:== Getting Transcript with Faber - Onboarding ==
INFO:__main__:------------------------------
INFO:__main__:"Faber" -> Create and store in Wallet "Faber Alice" DID
INFO:__main__:"Faber" -> Send Nym to Ledger for "Faber Alice" DID
INFO:__main__:"Faber" -> Send connection request to Alice with "Faber Alice" DID and nonce
INFO:__main__:"Alice" -> Create wallet
INFO:__main__:"Alice" -> Create and store in Wallet "Alice Faber" DID
INFO:__main__:"Alice" -> Get key for did from "Faber" connection request
INFO:__main__:"Alice" -> Anoncrypt connection response for "Faber" with "Alice Faber" DID, verkey and nonce
INFO:__main__:"Alice" -> Send anoncrypted connection response to "Faber"
INFO:__main__:"Faber" -> Anondecrypt connection response from "Alice"
INFO:__main__:"Faber" -> Authenticates "Alice" by comparision of Nonce
INFO:__main__:"Faber" -> Send Nym to Ledger for "Alice Faber" DID
INFO:__main__:==============================
INFO:__main__:== Getting Transcript with Faber - Getting Transcript Credential ==
INFO:__main__:------------------------------
INFO:__main__:"Faber" -> Create "Transcript" Credential Offer for Alice
INFO:__main__:"Faber" -> Get key for Alice did
INFO:__main__:"Faber" -> Authcrypt "Transcript" Credential Offer for Alice
INFO:__main__:"Faber" -> Send authcrypted "Transcript" Credential Offer to Alice
INFO:__main__:"Alice" -> Authdecrypted "Transcript" Credential Offer from Faber
INFO:__main__:"Alice" -> Create and store "Alice" Master Secret in Wallet
INFO:__main__:"Alice" -> Get "Faber Transcript" Credential Definition from Ledger
INFO:__main__:"Alice" -> Create "Transcript" Credential Request for Faber
INFO:__main__:"Alice" -> Authcrypt "Transcript" Credential Request for Faber
INFO:__main__:"Alice" -> Send authcrypted "Transcript" Credential Request to Faber
INFO:__main__:"Faber" -> Authdecrypt "Transcript" Credential Request from Alice
INFO:__main__:"Faber" -> Create "Transcript" Credential for Alice
INFO:__main__:"Faber" -> Authcrypt "Transcript" Credential for Alice
INFO:__main__:"Faber" -> Send authcrypted "Transcript" Credential to Alice
INFO:__main__:"Alice" -> Authdecrypted "Transcript" Credential from Faber
INFO:__main__:"Alice" -> Store "Transcript" Credential from Faber
INFO:__main__:==============================
INFO:__main__:=== Apply for the job with Acme ==
INFO:__main__:==============================
INFO:__main__:== Apply for the job with Acme - Onboarding ==
INFO:__main__:------------------------------
INFO:__main__:"Acme" -> Create and store in Wallet "Acme Alice" DID
INFO:__main__:"Acme" -> Send Nym to Ledger for "Acme Alice" DID
INFO:__main__:"Acme" -> Send connection request to Alice with "Acme Alice" DID and nonce
INFO:__main__:"Alice" -> Create and store in Wallet "Alice Acme" DID
INFO:__main__:"Alice" -> Get key for did from "Acme" connection request
INFO:__main__:"Alice" -> Anoncrypt connection response for "Acme" with "Alice Acme" DID, verkey and nonce
INFO:__main__:"Alice" -> Send anoncrypted connection response to "Acme"
INFO:__main__:"Acme" -> Anondecrypt connection response from "Alice"
INFO:__main__:"Acme" -> Authenticates "Alice" by comparision of Nonce
INFO:__main__:"Acme" -> Send Nym to Ledger for "Alice Acme" DID
INFO:__main__:==============================
INFO:__main__:== Apply for the job with Acme - Transcript proving ==
INFO:__main__:------------------------------
INFO:__main__:"Acme" -> Create "Job-Application" Proof Request
INFO:__main__:"Acme" -> Get key for Alice did
INFO:__main__:"Acme" -> Authcrypt "Job-Application" Proof Request for Alice
INFO:__main__:"Acme" -> Send authcrypted "Job-Application" Proof Request to Alice
INFO:__main__:"Alice" -> Authdecrypt "Job-Application" Proof Request from Acme
INFO:__main__:"Alice" -> Get credentials for "Job-Application" Proof Request
INFO:__main__:"Alice" -> Get Schema from Ledger
INFO:__main__:"Alice" -> Get Claim Definition from Ledger
INFO:__main__:"Alice" -> Create "Job-Application" Proof
INFO:__main__:"Alice" -> Authcrypt "Job-Application" Proof for Acme
INFO:__main__:"Alice" -> Send authcrypted "Job-Application" Proof to Acme
INFO:__main__:"Acme" -> Authdecrypted "Job-Application" Proof from Alice
INFO:__main__:"Acme" -> Get Schema from Ledger
INFO:__main__:"Acme" -> Get Claim Definition from Ledger
INFO:__main__:"Acme" -> Verify "Job-Application" Proof from Alice
INFO:__main__:==============================
INFO:__main__:== Apply for the job with Acme - Getting Job-Certificate Credential ==
INFO:__main__:------------------------------
INFO:__main__:"Acme" -> Create "Job-Certificate" Credential Offer for Alice
INFO:__main__:"Acme" -> Get key for Alice did
INFO:__main__:"Acme" -> Authcrypt "Job-Certificate" Credential Offer for Alice
INFO:__main__:"Acme" -> Send authcrypted "Job-Certificate" Credential Offer to Alice
INFO:__main__:"Alice" -> Authdecrypted "Job-Certificate" Credential Offer from Acme
INFO:__main__:"Alice" -> Get "Acme Job-Certificate" Credential Definition from Ledger
INFO:__main__:"Alice" -> Create and store in Wallet "Job-Certificate" Credential Request for Acme
INFO:__main__:"Alice" -> Authcrypt "Job-Certificate" Credential Request for Acme
INFO:__main__:"Alice" -> Send authcrypted "Job-Certificate" Credential Request to Acme
INFO:__main__:"Acme" -> Authdecrypt "Job-Certificate" Credential Request from Alice
INFO:__main__:"Acme" -> Create "Job-Certificate" Credential for Alice
INFO:__main__:"Acme" -> Authcrypt "Job-Certificate" Credential for Alice
INFO:__main__:"Acme" -> Send authcrypted "Job-Certificate" Credential to Alice
INFO:__main__:"Alice" -> Authdecrypted "Job-Certificate" Credential from Acme
INFO:__main__:"Alice" -> Store "Job-Certificate" Credential
INFO:__main__:==============================
INFO:__main__:=== Apply for the loan with Thrift ==
INFO:__main__:==============================
INFO:__main__:== Apply for the loan with Thrift - Onboarding ==
INFO:__main__:------------------------------
INFO:__main__:"Thrift" -> Create and store in Wallet "Thrift Alice" DID
INFO:__main__:"Thrift" -> Send Nym to Ledger for "Thrift Alice" DID
INFO:__main__:"Thrift" -> Send connection request to Alice with "Thrift Alice" DID and nonce
INFO:__main__:"Alice" -> Create and store in Wallet "Alice Thrift" DID
INFO:__main__:"Alice" -> Get key for did from "Thrift" connection request
INFO:__main__:"Alice" -> Anoncrypt connection response for "Thrift" with "Alice Thrift" DID, verkey and nonce
INFO:__main__:"Alice" -> Send anoncrypted connection response to "Thrift"
INFO:__main__:"Thrift" -> Anondecrypt connection response from "Alice"
INFO:__main__:"Thrift" -> Authenticates "Alice" by comparision of Nonce
INFO:__main__:"Thrift" -> Send Nym to Ledger for "Alice Thrift" DID
INFO:__main__:==============================
INFO:__main__:== Apply for the loan with Thrift - Job-Certificate proving  ==
INFO:__main__:------------------------------
INFO:__main__:"Thrift" -> Create "Loan-Application-Basic" Proof Request
INFO:__main__:"Thrift" -> Get key for Alice did
INFO:__main__:"Thrift" -> Authcrypt "Loan-Application-Basic" Proof Request for Alice
INFO:__main__:"Thrift" -> Send authcrypted "Loan-Application-Basic" Proof Request to Alice
INFO:__main__:"Alice" -> Authdecrypt "Loan-Application-Basic" Proof Request from Thrift
INFO:__main__:"Alice" -> Get credentials for "Loan-Application-Basic" Proof Request
INFO:__main__:"Alice" -> Get Schema from Ledger
INFO:__main__:"Alice" -> Get Claim Definition from Ledger
INFO:__main__:"Alice" -> Create "Loan-Application-Basic" Proof
INFO:__main__:"Alice" -> Authcrypt "Loan-Application-Basic" Proof for Thrift
INFO:__main__:"Alice" -> Send authcrypted "Loan-Application-Basic" Proof to Thrift
INFO:__main__:"Thrift" -> Authdecrypted "Loan-Application-Basic" Proof from Alice
INFO:__main__:"Thrift" -> Get Schemas, Credential Definitions and Revocation Registries from Ledger required for Proof verifying
INFO:__main__:"Thrift" -> Get Schema from Ledger
INFO:__main__:"Thrift" -> Get Claim Definition from Ledger
INFO:__main__:"Thrift" -> Verify "Loan-Application-Basic" Proof from Alice
INFO:__main__:==============================
INFO:__main__:==============================
INFO:__main__:== Apply for the loan with Thrift - Transcript and Job-Certificate proving  ==
INFO:__main__:------------------------------
INFO:__main__:"Thrift" -> Create "Loan-Application-KYC" Proof Request
INFO:__main__:"Thrift" -> Get key for Alice did
INFO:__main__:"Thrift" -> Authcrypt "Loan-Application-KYC" Proof Request for Alice
INFO:__main__:"Thrift" -> Send authcrypted "Loan-Application-KYC" Proof Request to Alice
INFO:__main__:"Alice" -> Authdecrypt "Loan-Application-KYC" Proof Request from Thrift
INFO:__main__:"Alice" -> Get credentials for "Loan-Application-KYC" Proof Request
INFO:__main__:"Alice" -> Get Schema from Ledger
INFO:__main__:"Alice" -> Get Claim Definition from Ledger
INFO:__main__:"Alice" -> Create "Loan-Application-KYC" Proof
INFO:__main__:"Alice" -> Authcrypt "Loan-Application-KYC" Proof for Thrift
INFO:__main__:"Alice" -> Send authcrypted "Loan-Application-KYC" Proof to Thrift
INFO:__main__:"Thrift" -> Authdecrypted "Loan-Application-KYC" Proof from Alice
INFO:__main__:"Thrift" -> Get Schemas, Credential Definitions and Revocation Registries from Ledger required for Proof verifying
INFO:__main__:"Thrift" -> Get Schema from Ledger
INFO:__main__:"Thrift" -> Get Claim Definition from Ledger
INFO:__main__:"Thrift" -> Verify "Loan-Application-KYC" Proof from Alice
INFO:__main__:==============================
INFO:__main__: "Sovrin Steward" -> Close and Delete wallet
INFO:__main__:"Government" -> Close and Delete wallet
INFO:__main__:"Faber" -> Close and Delete wallet
INFO:__main__:"Acme" -> Close and Delete wallet
INFO:__main__:"Thrift" -> Close and Delete wallet
INFO:__main__:"Alice" -> Close and Delete wallet
INFO:__main__:Close and Delete pool
INFO:__main__:Getting started -> done
```