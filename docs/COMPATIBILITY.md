# Browser compatibility and community testing

SockPilot is an early-stage MIT-licensed project. This page separates intended support from verified results so users can reproduce tests and report problems.

## Current status

The source version is 1.1.0 (see the extension manifest and package.json). Automated bridge and parser tests run in GitHub Actions. A tagged GitHub release and a completed real-browser compatibility matrix are not yet available.

| Environment | Status |
| --- | --- |
| Node.js 20, 22, 24 | Automated CI matrix configured |
| Brave on Windows 10/11 | Intended setup; full manual validation pending |
| Chrome / Edge (Chromium 116+) | Candidate environments; manual validation pending |
| macOS / Linux | Node.js bridge can be started manually; browser setup and compatibility not verified |
| Firefox / Safari | Not currently supported by the Chromium extension |

## Reproducible smoke test

Use your own authorized SOCKS5 provider and a disposable browser profile if possible.

1. Record your OS, browser and Node.js versions, and the SockPilot commit or version.
2. Follow the [installation guide](../README.md#quick-start) and start the bridge. Load the unpacked extension.
3. Connect with valid credentials and confirm an ordinary HTTP and HTTPS request succeeds.
4. Use Check IP and compare the result with your provider's expected exit IP.
5. Try invalid credentials and confirm the attempted configuration is rejected.
6. Disconnect and verify ordinary browser connectivity returns. Reconnect, stop the bridge, and record observed browser behavior; do not assume a guaranteed kill switch.
7. Run `npm test` and note any failures.

See the [full release checklist](RELEASE_CHECKLIST.md) for credential persistence, port changes, browser restart, policy conflicts and security checks.

## Share a result

Open a [GitHub issue](https://github.com/Vluuuu/sockpilot/issues/new/choose) with your environment, steps, expected and actual behavior, and a sanitized screenshot or log if useful. Both successful and unsuccessful tests help establish compatibility.

Never publish proxy credentials, pairing keys, private hostnames, or sensitive network details. Report vulnerabilities according to [SECURITY.md](../SECURITY.md).

## Scope

SockPilot routes browser HTTP/HTTPS TCP traffic through a local bridge, not all OS traffic. It is not a VPN, an anonymity tool, or a verified leak-prevention solution. Review the [security policy](../SECURITY.md) before relying on it for sensitive use.
