# PKCE Generator

Generate an OAuth 2.0 PKCE code_verifier and S256 code_challenge in your browser with the WebCrypto API, plus a plain-language explainer of why PKCE exists.

## Live demo

https://0xelitesystem.github.io/pkce-generator/

## Features

- One click generates an RFC 7636 code_verifier from the unreserved charset (A-Z, a-z, 0-9, hyphen, period, underscore, tilde) using crypto.getRandomValues with rejection sampling, so every character is uniformly random
- Adjustable verifier length from 43 to 128 characters (default 64), with a live entropy readout
- Computes the S256 code_challenge as base64url(SHA-256(verifier)) via crypto.subtle.digest
- Copy buttons for the verifier, the challenge, and code_challenge_method=S256, plus a one-click "copy as query params" string ready to paste into an authorize URL
- Bring-your-own-verifier mode: paste any verifier to validate charset and length against RFC 7636, with clear errors and the computed challenge
- Annotated two-step flow snippet showing exactly where the challenge goes (authorize request) and where the verifier goes (token exchange)
- Plain-language explainer covering the authorization-code interception attack, why public clients cannot hold a client_secret, how the verifier/challenge pair closes the hole, and why S256 beats plain
- Dark and light themes with your choice remembered locally
- Single HTML file with no external dependencies; works offline once loaded

## How it works

The page asks your browser's WebCrypto API for cryptographically strong random bytes and maps them onto the 66-character unreserved set that RFC 7636 allows, rejecting out-of-range bytes so there is no modulo bias. It then hashes the verifier with SHA-256 through crypto.subtle.digest and base64url-encodes the digest (plus and slash become hyphen and underscore, padding is stripped) to produce the challenge. If the browser does not expose crypto.subtle, which only happens outside a secure context, the tool explains that https or localhost is required instead of failing silently. This tool pairs well with the oauth-flow-debugger tool and the oauth-and-sso-basics-reference in the same portfolio: generate a pair here, step through the flow there.

## Privacy

Everything runs in your browser. The verifier and challenge are generated locally, never uploaded, and never sent anywhere. There are no analytics, no cookies, and no network requests of any kind.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT
