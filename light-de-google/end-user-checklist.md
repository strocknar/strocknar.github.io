---
---
# Your Google Workspace Migration Checklist

Use this checklist to move your email and personal data before your organization removes your Google Workspace account. Work through the steps in order. **Do not delete or cancel your Workspace account.** Your administrator will handle shared mail routing and tell you when it is ready.

For technical background, see the [full migration guide](03-migration). For administrator-only tasks, see the [administrator runbook](administrator-runbook).

## Before you start

Ask your administrator to confirm:

- [ ] Who to contact for help with DNS and the Workspace account.
- [ ] Whether your Workspace account allows app passwords, if you plan to transfer old mail with `imapsync`.
- [ ] Who to contact for help with mail migration.

You will need your phone, access to your Workspace account, and enough time to check that your important data arrived before your old account is removed.

## 1. Create and secure your new Gmail account

Use a new personal Gmail account as your long-term archive. Do not use the Workspace account you are leaving.

1. A new Gmail Account should have been created for you. If not, create the Gmail account at [accounts.google.com/SignUp](https://accounts.google.com/SignUp).
2. **Sign up for Google One using this new Gmail account.** Before choosing a plan, check the profile icon/email shown in Google One to make sure you are not signed in to your old Workspace account. Choose storage that fits the mail, files, and photos you intend to keep.
3. Open [one.google.com/storage](https://one.google.com/storage) and confirm that the subscription and storage are associated with the new Gmail account.

Google One adds storage to this account; it does not replace a separate backup. Keep another copy of important exports until you have verified the migration.

## 2. Wait for your administrator to set up mail routing

1. **Set up email forwarding from your Workspace account to your new Gmail account**. While signed in to your Workspace account:
   1. Go to [mail.google.com](https://mail.google.com) or [gmail.google.com](https://gmail.google.com).
   2. Click the gear icon ⚙ and select **See all settings**.
   3. Go to **Forwarding and POP/IMAP** tab.
   4. Under "Forwarding", check **Forward a copy of incoming mail to** and enter your new Gmail address.
   5. Click **Save Changes**.
   6. Check your new Gmail account for a message from Google asking you to confirm the forwarding address.
   7. Open that confirmation message and click **Confirm**.


Your administrator will configure PurelyMail and your domain’s DNS. You do not need to create a PurelyMail account or change DNS yourself.

1. Give your administrator the custom-domain address or addresses you use and the new Gmail address where you want mail delivered.
2. The administrator will set up forwarding and test it before changing DNS.
3. Wait for the administrator to confirm the DNS change is complete and tell you how to obtain your PurelyMail SMTP login details.

If the administrator asks you to verify a test message, confirm whether it arrived in your new Gmail account. Do not send passwords or app passwords to the administrator.

## 3. Set up email on your devices

After your administrator confirms the DNS change:

1. Install Thunderbird on each device. On Android, install Thunderbird for Android from Google Play or F-Droid.
2. Add your new Gmail account using Google sign-in (OAuth).
3. Add an identity for each custom-domain address in Thunderbird’s account settings. Set the SMTP server to `smtp.purelymail.com`, port `465`, with SSL/TLS. Use the PurelyMail username and app password provided through your administrator’s approved secure process; do not use your main account password or share the app password.
4. Send a test message from each custom-domain identity to an address you can check. Reply to it and confirm the reply uses the correct From address.
5. Send a message to each custom-domain address and confirm it arrives in the new Gmail account.
6. On your phone, mark a message as read. Confirm that Thunderbird shows it as read on your other device.

The PurelyMail routing rule forwards incoming mail to Gmail. Do not add PurelyMail as a second inbox unless your administrator says a separate mailbox has been set up for you.

## 4. Move your data to your new Google account

Your Google One storage is shared across Gmail, Drive, and Photos, so keep an eye on available space as you move data.

### Mail

- Forward important messages you need to keep from your Workspace Gmail to your new Gmail address. Confirm they arrive in your new Gmail account.
- For a complete historical backup, open [Google Takeout](https://takeout.google.com), choose **Deselect all**, select **Mail**, create the export, and save the downloaded archive somewhere safe. The `.mbox` export is a backup; importing the full archive into Gmail requires a desktop mail client or help from a technical administrator.

### Drive files

1. In the old account, create a folder for the files you want to move and put those files in it.
2. Share the folder with your new Gmail account as an Editor.
3. Sign in to the new account, open the shared folder, and make copies of the files you need to own in the new account.
4. Open several copied files to make sure they work before removing anything from the old account.

### Photos

To copy photos into your new Google Photos library:

1. While signed in to the old account, open [Google Photos](https://photos.google.com) and go to **Settings → Sharing → Partner sharing**.
2. Choose **All photos**, enter your new Gmail account, and send the invitation.
3. Sign in to the new account and accept the invitation. Turn on the option to save the shared photos to your library.
4. For an independent backup, use [Google Takeout](https://takeout.google.com), select **Google Photos**, create the export, and save all downloaded parts.
   4. For an independent backup, use [Google Takeout](https://takeout.google.com) to export all photos.
      This is recommended as an extra safety measure beyond the Partner Sharing option.


### Contacts

1. In the old account, open [Google Contacts](https://contacts.google.com), choose **Export**, select **Google vCard**, and download the `.vcf` file.
2. Switch to the new account, return to Google Contacts, choose **Import**, and select the downloaded file.
3. Check that your important contacts appear in the new account.

### Calendar

1. In the old account, open [Google Calendar](https://calendar.google.com) in a browser. If needed, turn on **Desktop site** in the browser menu.
2. Open **Settings → Import & export → Export** and save the downloaded ZIP file.
3. Extract the ZIP using your phone’s file app, then sign in to the new account and open **Calendar Settings → Import & export → Import**.
4. Select the `.ics` file and check that important events appear in the new calendar.

### Check Google One storage

Mail, Drive, and Photos use the same Google storage pool. Check [one.google.com/storage](https://one.google.com/storage) after each large transfer. If the account reaches its storage limit, incoming email may stop arriving. Upgrade the plan or remove unneeded data before the limit is reached.

## 5. Move notes, passwords, and account access

Complete these steps as part of your migration.

### Google Keep notes

1. In Keep, share notes you need with your new Gmail account.
2. In the new account, open each shared note, choose **More → Make a copy**, and confirm the copy is saved under the new account. Sharing alone does not transfer ownership.

### Passwords

If you want to keep using Google Password Manager, first sign Chrome in to your new Gmail account and turn on sync. If you use Vaultwarden or Bitwarden, have that app ready. Then:

1. In Chrome, export passwords from the old account’s Password Manager as a CSV file.
2. Import the file into your chosen destination:
	- **Google Password Manager:** In Chrome signed in to your new Gmail account, open **Settings → Password Manager → Settings → Import passwords** and select the CSV file. Confirm the new account is selected.
	- **Vaultwarden or Bitwarden:** Open the password manager’s import tool, choose the Chrome CSV format, and select the file.
3. Check that the passwords appear in the destination account, then test several important logins on each device.
4. Delete the CSV file and clear it from Downloads. It contains readable passwords; do not email or share it.

### Two-factor codes and passkeys

- Move or export codes from Google Authenticator before the old account closes. Re-import them into the account or authenticator you will keep.
- Check [g.co/passkeys](https://g.co/passkeys) for passkeys saved to the old account. Re-register those services using your new account or a hardware security key.
- Keep recovery options current. Make sure the new Gmail account’s recovery email is your working custom-domain address.

### Chrome sync and Google sign-in

- Sign Chrome in to your new Gmail account and confirm your bookmarks and other synced browser data are present.
- Review the third-party apps connected to the old Google account under its **Security** settings. For each service that uses **Sign in with Google**, add a password or change its sign-in method before Workspace closes.
- Update your email address with banks, subscriptions, work contacts, and other services that still list the old account.

### Other Google data and services

- Check [Google Takeout](https://takeout.google.com) for any other data you want to keep. Export only what you need, or select all for an archive.
- Transfer app-specific backups (for example, WhatsApp chats) using that app’s own transfer process. These backups may not appear in Takeout.
- If you use Google Voice, contact your administrator now. An organization-owned number may need to be transferred or released before the Workspace account is removed.
- Change your search engine to DuckDuckGo if that is part of your move away from Google.

## 6. Final check: tell your administrator when you are ready

Do not ask for Workspace cancellation until you can check every item that applies to you:

- [ ] New Gmail receives forwarded mail and Google One is active on the new account.
- [ ] Thunderbird can send and receive using each custom-domain address.
- [ ] Important historical mail is imported or safely archived.
- [ ] Drive files and photos are present in the destination and open correctly.
- [ ] Contacts and calendar events are present in the destination.
- [ ] Keep notes have copies owned by the new account.
- [ ] Passwords, authenticator codes, and passkeys are available outside the old account.
- [ ] Chrome data and third-party sign-ins have been moved or updated.
- [ ] Any app backups and Google Voice number have been handled.
- [ ] Google One storage has enough room for ongoing mail and data.

Tell your administrator when you have finished and report anything you could not move. Keep the old account active until the administrator confirms the final transition date. See [Cutover and Post-migration](04-cutover-and-post-migration) for the final verification and cancellation steps.
