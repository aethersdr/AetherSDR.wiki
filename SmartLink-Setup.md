# SmartLink Setup

SmartLink lets you operate your FlexRadio over the internet. AetherSDR supports the full SmartLink sign-in and connection flow, including audio, panadapter and waterfall streaming.

Can't forward ports at the station (CGNAT, Starlink, cellular)? On a FLEX-8000 series or Aurora radio, see [[Tailscale Remote Access]]. It needs no port forwarding and runs on Tailscale's free plan.

## Requirements

- A FlexRadio registered with SmartLink
- Port forwarding on the router at the radio's location (TCP 4994, UDP 4993), or UPnP

## Radio setup (at the station)

1. Open SmartSDR for Windows → **Settings** → **SmartLink Setup**.
2. Log in with your FlexRadio account.
3. Click **Register** to register the radio with SmartLink.
4. Under **Network Settings**, configure port forwarding:
   - **Forward TCP Port:** 4994 (external) → 4994 (internal)
   - **Forward UDP Port:** 4993 (external) → 4993 (internal)
   - Target: the radio's LAN IP address
5. Click **Test** — both indicators should be green.

## Connecting from AetherSDR (remote)

1. Open the connect panel (**File → Connect to Radio…**, or the **+** on the title bar's radio tabs).
2. Choose **Remote with SmartLink**.
3. In **SmartLink account**, enter your FlexRadio account email and password and click **Sign In**.
4. Your radio appears in the list of remote radios. Select it and click **Connect Remote Radio**.

You stay signed in across restarts (see [Security](#security)).

On a slow or metered connection, tick **Use low bandwidth mode** under *Connection options for slower links* before connecting, and consider Opus audio compression — see [[Low Bandwidth Connections]].

## Certificate pinning

AetherSDR pins each SmartLink radio's TLS certificate on first use, to protect you from a man-in-the-middle.

- The first time you connect to a radio over SmartLink, AetherSDR stores the SHA-256 fingerprint of its certificate.
- On later connections the certificate must match. If it does not, the connection **pauses before authentication** and a warning shows the expected and presented fingerprints with two choices:
  - **Accept new certificate** — only if you know the certificate changed (for example after a firmware update or a radio replacement);
  - **Reject and disconnect** — the default.
- Nothing is sent that would authenticate you until you accept, so an impostor never gets a working session.

### Managing pins

**Radio Setup → ONLINE & APPEARANCE → SmartLink → Pinned SmartLink Certificates** lists each pinned radio with its **Host**, **SHA-256 fingerprint** and the date it was **Pinned**.

- **Forget selected** removes one pin.
- **Forget all** clears every pin after confirmation. Each radio is pinned again, silently, on its next connection.

Forget a pin only when you have deliberately changed a radio's certificate.

## Security

- Sign-in uses FlexRadio's identity provider, and all SmartLink connections use TLS with certificate pinning (above).
- Your password is not stored. The SmartLink **refresh token** is saved in the operating system's keychain, so AetherSDR signs you in automatically on the next launch. Builds without keychain support keep it for the current session only. See [[Settings and Backups]].
- Logs redact email addresses, tokens, IP addresses and serial numbers — see [[Support and Logging]].

## Limitations

- Port forwarding (or working UPnP) is required at the radio's location.
- Profile import/export (**Profiles → Import/Export Profiles…**) is disabled over SmartLink; use a direct LAN connection for it.

## Troubleshooting

- **Radio not listed after sign-in** — check that the radio is registered and the port test passes in SmartSDR.
- **Connection drops after about 10 seconds** — port forwarding is probably not set up correctly.
- **Listed but cannot connect** — check that TCP 4994 is forwarded to the radio.
- **Certificate mismatch warning** — see [Certificate pinning](#certificate-pinning). If you did not change anything at the station, choose **Reject and disconnect**.
- Turn on the **SmartLink**, **Audio** and **VITA-49** log categories in **Help → Support & Diagnostics…** before reporting a problem.
