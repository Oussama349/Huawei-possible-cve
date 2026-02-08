# Huawei-possible-cve

Unauthenticated and Cross-Origin Accessible Management APIs in Huawei B622-335 Router
Summary

Multiple management API endpoints on the Huawei B622-335 4G CPE router (EMUI WebUI 6.0) are accessible without authentication and can be invoked cross-origin. These endpoints disclose sensitive operational and network information to unauthenticated users on the local network and can be accessed by arbitrary third-party websites via Cross-Site Request Forgery (CSRF).

The vulnerability stems from missing authentication enforcement on specific API endpoints combined with lack of origin/referer validation and CSRF protections.

Affected Product

Vendor: Huawei

Product: Huawei B622-335 (4G CPE)

Firmware / UI: EMUI WebUI 6.0

Interface: Web management interface

Attack Surface: LAN-accessible HTTP/HTTPS management APIs

Vulnerability Class

CWE-306 – Missing Authentication for Critical Function

CWE-200 – Exposure of Sensitive Information

CWE-352 – Cross-Site Request Forgery (CSRF)

Affected Endpoints (Confirmed)

The following endpoints were verified to return valid responses while fully logged out, without cookies or authentication headers:

1. Traffic statistics disclosure
GET /api/monitoring/traffic-statistics


Returns:

Current upload/download rates

Total traffic counters

Connection uptime

Historical traffic statistics

2. Network operator / PLMN disclosure
GET /api/net/current-plmn


Returns:

ISP name

MCC/MNC identifiers

Radio Access Technology (RAT)

3. System online state
GET /api/system/onlinestate?devid=all


Returns:

Device model and identifiers

Firmware / upgrade state

Internal system metadata

Authentication Bypass Evidence

Requests were made while logged out

No SessionID cookie was present

Requests succeeded over both HTTP and HTTPS

Identical responses were returned regardless of authentication state

Example (logged out):

curl http://192.168.1.1/api/monitoring/traffic-statistics


Response:

<response>
  <CurrentConnectTime>...</CurrentConnectTime>
  <CurrentUpload>...</CurrentUpload>
  <CurrentDownload>...</CurrentDownload>
  <TotalUpload>...</TotalUpload>
  <TotalDownload>...</TotalDownload>
</response>

Cross-Origin (CSRF) Confirmation

The vulnerable endpoints were successfully accessed from a different origin, confirming the absence of CSRF protections.

Proof of Concept (cross-origin)
<!DOCTYPE html>
<html>
<body>
<script>
fetch("https://192.168.1.1/api/monitoring/traffic-statistics")
  .then(r => r.text())
  .then(t => document.body.innerText = t);
</script>
</body>
</html>


Observed behavior:

Request completed with HTTP 200 OK

Data transferred from the router

No Origin or Referer validation performed

No CSRF token required
