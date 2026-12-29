<h1>Enrollment Provisioning in Okta </h1>
This tutorial outlines the enrollment and provisioning of users after importing accounts from
Microsoft Entra ID into Okta. Since imported users are initially inactive, I went through the
activation process by setting temporary passwords, logging in as users, completing enrollment
requirements, and verifying that accounts are fully functional and ready for use within the Okta
environment.<br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Enrolled all three users below from Inactive to Active status.</h2>
<p>
<img width="794" height="149" alt="Screenshot 2026-06-25 164817" src="https://github.com/user-attachments/assets/cb426112-04b2-452a-90d8-e984584deb45" 
" />


---

## Security objective and validation plan

**Okta activation and enrollment.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Three imported users enrolled from inactive to active. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Document activation states and verify redacted evidence; no temporary passwords in repo.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Check permitted enrollment for a test account and validate failure/cleanup.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
