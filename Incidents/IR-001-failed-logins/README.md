# IR-001 — Multiple Failed Login Attempts

**Ticket Type:** SOC Incident Ticket  
**Severity:** Medium  
**Status:** Under investigation  
**Scope:** Windows endpoint | Authentication monitoring  

---

## 1. Incident Summary

The activity was identified through Windows Security Event ID `4625`, collected by Splunk Universal Forwarder and analyzed in Splunk Enterprise.

## 2. Initial Triage

- Reviewed the event details.
- Identified the targeted account.
- Confirmed that multiple failed authentication events were present.
- Checked whether the activity originated from the controlled lab simulation.

## 3. Investigation

**SPL query used:**

```spl
index=main EventCode=4625
| table _time host EventCode Account_Name Logon_Type
| sort - _time
```

**Additional investigation:**

- Reviewed Event ID `4624` for successful logons.
- Examined logon types and failure reasons.
- Checked whether other accounts were targeted.
- Compared the event timestamps to the simulation timeline.

## 4. Investigation Findings

| Observation | Result |
| --- | --- |
| Failed logons | 6 |
| Target account | `vboxuser` |
| Successful login afterward | Not observed |
| Activity origin | Controlled lab simulation |

## 5. Severity & Impact Assessment

**Medium — Lab assessment**

Repeated authentication failures indicate potential password-guessing behavior.

No successful unauthorized authentication was identified in the reviewed evidence. Actual compromise was not established.

## 6. Response Actions

- Validated the simulated activity.
- Reviewed related authentication events.
- No account lockout or IP blocking was performed because this was an authorized lab simulation.
- In a production environment, recommended verifying the source with the account owner and considering containment if malicious activity were confirmed.

## 7. Escalation & Closure

- **Escalation:** Not required for this controlled simulation.
- **Disposition:** Confirmed simulated activity.
- **Status:** Closed — Lab investigation.

## 8. Lessons Learned

- Repeated failed logins can indicate password-guessing activity.
- Authentication failures should be correlated with successful logons.
- Detection thresholds should account for normal user behavior to reduce false positives.

---

