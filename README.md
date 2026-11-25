# PKCE S256 Pair Maker

Generate an OAuth 2.0 PKCE code_verifier and S256 code_challenge in your browser with the WebCrypto API, plus a plain-language explainer of why PKCE exists.

**Live demo:** https://0xelitesystem.github.io/pkce-s256-pair-maker/

## Live demo

https://0xelitesystem.github.io/pkce-s256-pair-maker/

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

## Use

1. Click generate to create a code_verifier, and adjust the length from 43 to 128 if needed.
2. Copy the S256 code_challenge into your authorize request, or use copy as query params.
3. Keep the verifier and send it in the token exchange.
4. To check an existing verifier, paste it in bring-your-own-verifier mode and read the validation result.

## Why this exists

Testing an OAuth flow needs a verifier and challenge pair, and generating one on a third-party site means handing it a value from your auth flow. This is one HTML file that uses the browser WebCrypto API, with no tracking and no network calls. MIT licensed.

## Privacy

Everything runs in your browser. The verifier and challenge are generated locally, never uploaded, and never sent anywhere. There are no analytics, no cookies, and no network requests of any kind. The only thing the page writes to your browser is your light or dark theme choice, saved in localStorage under the key `pkce-generator-theme` when you press the theme button, so the page opens in the same theme next time. Clear site data to remove it.

## Run locally

```
git clone https://github.com/0xelitesystem/pkce-s256-pair-maker
cd pkce-s256-pair-maker
```

Then open `index.html` in any browser. Or serve the folder with `python -m http.server` and visit http://localhost:8000. WebCrypto `crypto.subtle` needs a secure context, so if your browser withholds it on a `file://` page, use the local server.

## Build

No build step. The whole tool is one file, `index.html`, with its CSS and JavaScript inline.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT
