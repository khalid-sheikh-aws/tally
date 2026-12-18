# Tally sign-in page

Monzo only emails `https://` sign-in links, so Tally's OAuth redirect points here. This page immediately hands the `code` and `state` back to the Tally app via `tally://monzo?...`. It stores nothing; the code is useless without the client secret that lives in the phone's Keychain.

Redirect URL to register on a Monzo client: `https://khalid-sheikh-aws.github.io/tally/`
