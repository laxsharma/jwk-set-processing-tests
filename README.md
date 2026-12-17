# Test cases for draft-laxsharma-jose-jwk-set-processing

Test cases for the Internet-Draft "Processing Keys That Cannot Be Used in JSON Web Key (JWK) Sets"
(draft-laxsharma-jose-jwk-set-processing-00):
https://datatracker.ietf.org/doc/draft-laxsharma-jose-jwk-set-processing/

Comments on the draft go to the JOSE working group list, jose@ietf.org. Problems with a case can be raised as
issues here.

Each case gives a JWK Set, one or more tokens, and the result a consumer that follows the draft reaches. Each
set is given as a JSON object in `fetches`. Where a set cannot be written as a parsed object (V18 c repeats a
parameter name), the file also gives the exact text to serve, in `fetches_text`.

## Contents

- `spec/cases.xml`: the case list, with the item, condition or section of the draft that each case relies on.
  V1 to V20 and M1 to M14: the token `{"alg":"RS256","kid":"r1"}` signed with "r1" verifies. R1 to R6: the token
  is rejected.
- `cases/`: one JSON file per case, with every set and token in full.
- `keys/test-keys.json`: the keys, random values and signatures the cases use. TEST ONLY. Every private key here
  is published, in Appendix A.2 of RFC 7517, Appendix A.1 of RFC 9964 or in this file; never use any of them for
  anything else.

## Running a consumer against a case

For each variant in a case file:

1. Serve the text in `fetches_text` (or `fetches`, if a case has no text form) at a URL from which the consumer
   retrieves its JWK Set, in order when there is more than one copy. A token's `after_fetch` says which copy must
   be in place.
2. Present each token's `jws` to the consumer, allowing the algorithms in `allowed_algs`, with `iss`, `aud` and
   time checks set to the case's `claims`.
3. Compare the result with the token's `expected` ("verifies" or "rejected"). A token with `depends_on` gives
   `expected` only for a consumer that meets its `condition`; report its result without judging it otherwise.

Every expected result assumes that the consumer retrieves the set from a location and follows the SHOULDs of
Section 3.3 of the draft. A set given to the consumer by value may be refused under Section 3.1 where a member
indicates a fault at the publisher, and item 10 does not apply to it, so R1's token would verify. V19's case
token tests the SHOULD to try every candidate. Tokens without "kid" that are expected to verify carry
`depends_on` "nokid-limit", because Section 3.3 lets a consumer reject a JWS without "kid" that has more
candidates than a limit it sets.

Every variant that adds a member appears twice, with that member first and last in the `keys` array; both must
give the same result. Cases that list kinds "separately" have one lettered variant per kind. R4, V20 and R6 add
no member and have one variant each. A variant with `role` "supplementary" (R5-r1only) is not judged. Tokens
with `role` "case" are the ones the case list judges; any other token is supplementary and is described in its
`reason`.

## What is not here

No results for particular libraries or products are published here.

## Licence

BSD 3-Clause; see `LICENSE`. The key "r1" is the RSA key of RFC 7517 Appendix A.2 and "akp-rfc9964" the ML-DSA-44
key of RFC 9964 Appendix A.1; code components of RFCs are available under the Revised BSD License, as the IETF
Trust Legal Provisions describe.
