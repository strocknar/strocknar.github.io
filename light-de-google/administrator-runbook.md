---
---
# Administrator Runbook: Prepare the Mail Migration

This runbook is for the person who controls the organization’s Google Workspace, PurelyMail, or Route 53 settings. Send the [End-user migration checklist](end-user-checklist) to each person migrating their account.

## Responsibilities at a glance

| Administrator | End user |
|---|---|
| Configure PurelyMail routing and update DNS for each custom domain after forwarding passes its test. | Create and secure their personal Gmail archive account and Google One subscription; provide the addresses needed for routing. |
| Check Workspace policies that affect migration and handle organization-owned Google Voice numbers. | Set up Thunderbird and migrate their own mail, files, photos, contacts, settings, and sign-ins. |
| Verify the shared setup with the end user and keep Workspace active during the migration. | Tell you when their checklist is complete and their data is verified. |

Do not ask users to share account passwords or app passwords with you. Do not cancel Workspace as part of this preparation. Cancellation is a separate final step after every user has confirmed they are ready.

## 1. Collect the information you need

For each person, record:

- The custom domain or domains they use.
- The destination Gmail address they created for their archive.
- Who controls each domain’s DNS zone in Route 53.
- Whether the person is using a homelab destination or keeping data in Gmail.
- Whether a Google Voice number is organization-owned and must be transferred or released.

Use an approved, access-controlled place for this inventory. Do not collect passwords.

## 2. Configure PurelyMail routing

Create or use the organization-managed PurelyMail account for routing. Do not ask users to create or share a PurelyMail account for this setup.

For each user and custom domain:

1. Add the domain to the PurelyMail account managed by the organization.
2. Create a catch-all routing rule that forwards mail for that domain to the user’s new Gmail address. Confirm the destination address with the user before saving it.
3. Check that the rule applies to the correct domain and that the destination is spelled correctly.
4. Send a test message to the PurelyMail subdomain address and confirm it arrives in the user’s new Gmail account.

Do not change the domain’s MX records until the forwarding test passes. The routing rule forwards mail; it does not create a separate PurelyMail inbox for the user.

## 3. Update the domain’s Route 53 records

Make these changes only after the user confirms that the PurelyMail forwarding test passed. Agree on a cutover time with the user and repeat for each domain.

- **MX:** point the domain (`@`) to `mailserver.purelymail.com` at priority `50`. Remove or replace the old Workspace MX records only when the cutover is approved.
- **SPF:** authorize PurelyMail in the TXT record at `@`. Preserve authorization for every other active sender; for example, keep Workspace authorized while it is still sending mail. Publish exactly one SPF record—update the existing record rather than adding a second one.
- **DKIM:** add all three CNAME records:
  - `purelymail1._domainkey` → `key1.dkimroot.purelymail.com`
  - `purelymail2._domainkey` → `key2.dkimroot.purelymail.com`
  - `purelymail3._domainkey` → `key3.dkimroot.purelymail.com`
- **DMARC:** retain and review any existing DMARC policy. If the domain has no DMARC record, add either a TXT record at `_dmarc` with `v=DMARC1; p=none;` or PurelyMail’s CNAME, `_dmarc` → `dmarcroot.purelymail.com`. Do not create both at the same name.

Before saving, review the complete record set and avoid changing unrelated records. DNS console field formats vary; enter record names and targets according to Route 53’s instructions.

## 4. Verify mail flow with the user

After the MX change has taken effect, have the user test receiving and sending from their custom-domain address in Thunderbird. Confirm that incoming mail reaches the archive Gmail account and that replies use the intended custom-domain identity.

Do not treat the DNS update alone as proof that mail is working. Resolve delivery or authentication problems before users rely on the new route.

## 5. Check Workspace-specific blockers

- If the user plans to use `imapsync` for historical mail, check whether Workspace policy allows that user to create an app password. App passwords require 2-Step Verification and may be disabled by the organization. Tell the user what is permitted; never request that they send you the password.
- If a Google Voice number is organization-owned, coordinate its transfer or release with the user before the account is removed. Voice numbers and their history may not be recoverable after account deletion.
- Do not change or remove a user’s Workspace account while they are still moving data or updating sign-ins.

## 6. Hand off and track completion

Send each user the [End-user migration checklist](end-user-checklist) and provide:

- The custom-domain address or addresses they should add to Thunderbird.
- Confirmation that the user’s PurelyMail forwarding test passed, and the expected DNS cutover time.
- PurelyMail SMTP setup details and app password through an approved secure method. Use a user-specific credential where available; do not send passwords in ordinary email or chat.
- The name of the person to contact if mail does not arrive or send successfully.
- Any Workspace app-password restriction that affects their chosen migration path.
- The homelab operator’s contact details, if applicable.

Keep Workspace active until each user has completed their checklist and confirmed that important data and sign-ins are accounted for. Use [Cutover and Post-migration](04-cutover-and-post-migration) for the later verification and cancellation process.
