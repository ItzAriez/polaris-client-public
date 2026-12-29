# Polaris Client – public files

This repository only contains what players need without access to the private source code:

- the installers of the newest version and `SHA256SUMS.txt` under [Releases](https://github.com/ItzAriez/polaris-client-public/releases)
- `browser/`: the browser edition. [Install the userscript](https://raw.githubusercontent.com/ItzAriez/polaris-client-public/main/browser/polaris-client.user.js) with Tampermonkey or Violentmonkey, or [the UserCSS](https://raw.githubusercontent.com/ItzAriez/polaris-client-public/main/browser/polaris-client.user.css) with Stylus. `polaris-client.css` is the plain CSS for any style loader. Both update themselves.
- every change of every version: [CHANGELOG.md](CHANGELOG.md)
- `updates/`: signed updates (profiles, roles, badges, themes, texts, features) uploaded by the Owner Client

No source code, no private key. Clients only accept files with a valid signature.
