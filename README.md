# Wazuh Authentication Log Analysis

## Project overview

I used a Wazuh SIEM lab to collect and review Windows Security failed logon events (Event ID 4625) from a Windows 11 endpoint. The goal was to distinguish a controlled test event from other observed authentication failures and document what the available evidence supports.

## Lab setup

- SIEM: Wazuh 4.14.11
- Endpoint: Windows 11, monitored with the Wazuh agent
- Analysis area: Wazuh Threat Hunting
- Event reviewed: Windows Security Event ID 4625
- Wazuh rule observed: 60122, level 5

## Findings

### Controlled test

I deliberately generated a failed logon using a lab-only fake account.

- Target account: `WazuhLabFake`
- Event ID: 4625
- Logon type: 2 (interactive)
- Source address: `::1` (loopback)
- Substatus: `0xc0000064` (account name not found)
- Wazuh alert: `Logon Failure - Unknown user or bad password`

This was a controlled test, not evidence of an attacker.

### Other observed event

A separate event targeted the Windows account `MS29`. The event listed `chrome.exe` as the process and `Advapi` as the logon process. I refreshed a page in Chrome at approximately the same time, so that activity may be related; the event alone cannot confirm the cause.

- Event ID: 4625
- Target account: `MS29`
- Logon type: 2 (interactive)
- Source address: `::1` in one event; blank in another
- Failure reason: `%%2313`
- Substatus: `0xc000006e` (account restriction)
- Wazuh alert: `Logon Failure - Unknown user or bad password`

The failure-reason field is generic, while the substatus indicates an account restriction. I have not determined which restriction applied. The timing makes the Chrome page refresh a possible explanation, but this remains unconfirmed.

## Assessment

The lab-only `WazuhLabFake` event confirmed that Windows failed-logon telemetry reached Wazuh and produced an alert. The separate `MS29` event is documented as an unexplained failure with a possible connection to Chrome activity. Neither event, by itself, establishes malicious activity.

## What I learned

- How to review Windows Event ID 4625 alerts in Wazuh.
- How to inspect target account, logon type, source address, process, and status fields.
- Why a SIEM alert needs context before it is classified as suspicious.
- How to separate a controlled lab test from an unrelated observed event.

## Privacy

Screenshots and examples should be reviewed and redacted before public sharing. Do not publish passwords, authentication keys, security identifiers (SIDs), personal account details, or unredacted host and network information.
