UCAN Expert Blog / Thread Content



Title:

Unlocking Storacha with UCANs: Decentralized Authorization Made Simple



Content (for a blog / X thread):



In this post, we’ll explore UCANs — the User‑Controlled Authorization Networks — and explain how Storacha uses them to make secure, decentralized access control possible.



1\. What are UCANs?

UCANs are cryptographically signed tokens that let a user delegate specific “abilities” to others in a trust-minimized way. Instead of logging in through OAuth, users can delegate precisely what they want others to do, like upload files or list data — without giving up their full credentials.



In Storacha, UCANs power access control for Spaces: a user (or agent) can be granted the ability to upload, index, or manage files without needing a central server to check permissions.



2\. How UCANs differ from traditional auth (OAuth / JWT)



Decentralized vs Centralized: UCANs are verified with public-key cryptography and don’t rely on a central identity server for verifying every request. In OAuth, you often hit a token server to verify.



Fine-Grained Delegation: With UCANs, you can grant very specific abilities (upload/add, space/index/read, etc.). OAuth / JWT tokens are typically broader or tied to scopes controlled on the server side.



Time-limited \& Revocable: UCANs can expire or be re-delegated. While JWT or OAuth tokens can also expire, their revocation often requires server-side tracking.



Self-verifying: Anyone with the UCAN and the issuer’s public key can verify its validity—no round-trip to a central authority is required once it's issued.



3\. Security Benefits



Least-privilege model: You only give away the permissions you want.



Zero-trust delegation: Even if someone gets your UCAN, they can only do what you allowed, and only until it expires.



Decentralized trust: No single point of failure; your ability to verify a UCAN doesn’t require a central server.



Cryptographic assurance: UCANs are signed and tamper-evident.



4\. How Delegation Works in Storacha



The Space Owner creates a UCAN for an agent or user, specifying the scope (abilities) and expiration.



The UCAN is signed with the owner’s private key and sent to the delegate.



The Agent or User receives the UCAN and uses it with the Storacha JS client to call authorized methods (like upload or list).



Optionally, that agent can further delegate a subset of those abilities to another DID, chaining the trust.



Example Flow:



Alice owns a Storacha Space.



Alice gives Bob a UCAN that only allows upload/add.



Bob's app uses that UCAN to upload files to Alice’s Space.



Bob cannot delete or modify other files, because the UCAN only grants upload.



References \& Learning:



UCAN Working Group: https://github.com/ucan-wg



Storacha Docs: https://docs.storacha.network/

