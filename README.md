# Test cases for draft-laxsharma-jose-jwk-set-processing

Test cases for the Internet-Draft "Processing Keys That Cannot Be Used in JSON Web Key (JWK) Sets"
(draft-laxsharma-jose-jwk-set-processing-00).

Each case gives a JWK Set, one or more tokens, and the result a consumer that follows the draft reaches. The
sets are given as the exact JSON text to serve, because some cases (a repeated parameter name, for example)
cannot be written as a parsed object.

## Contents

- `spec/cases.xml`: the case list, with the item of Section 3.2 or the condition of Section 3.3 of the draft that
  each case relies on. V1 to V19 and M1 to M14: the token `{"alg":"RS256","kid":"r1"}` signed with "r1"
  verifies. R1 to R5: the token is rejected.
- `cases/`: one JSON file per case, with every set and token in full.
- `keys/test-keys.json`: the keys, random values and signatures the cases use. TEST ONLY. Every private key here
  is published, in Appendix A.2 of RFC 7517, Appendix A.1 of RFC 9964 or in this file; never use any of them for
  anything else.

## Running a consumer against a case

For each variant in a case file:

1. Serve the text in `fetches_text` (or `fetches`, if a case has no text form) as the consumer's JWK Set, in
   order when there is more than one copy. A token's `after_fetch` says which copy must be in place.
2. Present each token's `jws` to the consumer, allowing the algorithms in `allowed_algs`, with `iss`, `aud` and
   time checks set to the case's `claims`.
3. Compare the result with the token's `expected` ("verifies" or "rejected").

A case whose set has an added member has two variants, with that member first and last in the `keys` array; both
must give the same result. Tokens with `role` "case" are the ones the case list judges; any other token is
supplementary and is described in its `reason`.

## What is not here

No results for particular libraries or products are published here.

## Licence

BSD 3-Clause; see `LICENSE`. The key "r1" is the RSA key of RFC 7517 Appendix A.2 and "akp-rfc9964" the ML-DSA-44
key of RFC 9964 Appendix A.1; code components of RFCs are available under the Revised BSD License, as the IETF
Trust Legal Provisions describe.
