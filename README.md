\# Pilot Console



This repository contains an \*\*experimental console client\*\* used to observe

how humans interact with systems operating under the PMP protocol.



This repository does not define PMP.

It does not expose security choices to the user.

It does not act as a reference client.



---



\## Purpose



The purpose of this console is to:



\- Exercise PMP flows from a user perspective

\- Observe usability without exposing cryptographic or trust decisions

\- Reveal where PMP introduces friction or clarity in real use



The console exists to test \*\*experience\*\*, not correctness.



---



\## Scope



This repository is limited to:



\- Creating and managing a local identity

\- Sending and receiving PMP-mediated actions

\- Displaying trust state and outcomes



All security decisions are delegated.



---



\## Non-goals



This repository will never:



\- Expose cryptographic primitives

\- Ask the user to make trust or security decisions

\- Act as a reusable SDK or official client

\- Optimize for completeness or polish



---



\## Relationship to other pilot repositories



\- Scoped by: `pilot-spec`

\- Uses behavior observed in: `pilot-foundation`

\- Interacts through: `pilot-adapter`



This repository owns none of the above.



