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

A separate event targeted my local Windows account (redacted). The event listed `chrome.exe` as the process and `Advapi` as the logon process. I refreshed a page in Chrome at approximately the same time, so that activity may be related; the event alone cannot confirm the cause.

- Event ID: 4625
- Target account: local account (redacted)
- Logon type: 2 (interactive)
- Source address: blank in the reviewed event
- Failure reason: `%%2313`
- Status and substatus: `0xc000006e` (account restriction)
- Wazuh alert: `Logon Failure - Unknown user or bad password`
- Windows event time: `2026-12-10T06:27:01.0293963Z` (UTC)
- Wazuh dashboard timestamp: `Dec 10, 2026 @ 10:59:50.889`

These are separate timestamp fields. Their difference alone does not establish the cause or indicate that the records are different events. The failure reason is generic, while the status and substatus indicate an account restriction. I have not determined which restriction applied. The Chrome page refresh is a possible explanation, but this remains unconfirmed.

## Assessment

The lab-only `WazuhLabFake` event confirmed that Windows failed-logon telemetry reached Wazuh and produced an alert. The separate event is documented as an unexplained failure with a possible connection to Chrome activity. Neither event, by itself, establishes malicious activity.

## What I learned

- How to review Windows Event ID 4625 alerts in Wazuh.
- How to inspect target account, logon type, source address, process, and status fields.
- Why a SIEM alert needs context before it is classified as suspicious.
- How to separate a controlled lab test from an unrelated observed event.

## Privacy

Before public sharing, redact passwords, authentication keys, security identifiers (SIDs), personal account details, and identifying host or network information from screenshots and examples.
