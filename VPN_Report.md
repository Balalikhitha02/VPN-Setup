# VPN Setup and Verification

## Steps performed
1. Checked original public IP using PowerShell.
2. Downloaded and installed ProtonVPN (free) and logged in.
3. Connected to a nearby VPN server.
4. Verified new IP and location using whatismyipaddress.com and PowerShell.
5. Tested browsing (Wikipedia) while VPN was connected.
6. Disconnected VPN and verified IP returned to original.

## Observations
- Original IP (before VPN): (screenshot of original_ip.png)
- VPN IP (while connected): (screenshots of vpn_ip_changed_browser.png and powerShell_ip_vpn.png)
- Browsing worked while VPN was active (browsing_test.png).
- Slight change in browsing speed was observed during the VPN session.

## Benefits of VPN
- Encrypts traffic on public networks.
- Masks public IP and approximate location.
- Useful to access geo-restricted content.

## Limitations
- Not 100% anonymity (VPN provider may log some data).
- Possible speed degradation.
- Some sites/services can block VPN traffic.

## Files included
- Screenshots
- Report: VPN_Report.md
