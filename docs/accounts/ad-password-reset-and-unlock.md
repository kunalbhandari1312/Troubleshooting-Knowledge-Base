# Fix: User forgot their password or is locked out (Active Directory)

| | |
|---|---|
| **Category** | Accounts |
| **Applies to** | Windows domain with Active Directory (lab: Windows Server domain controller) |
| **Status** | Tested |
| **Tested in lab** | Yes |
| **Drafted** | 2026-12-10 |

## Summary

Domain accounts lock after too many wrong password attempts, and users also forget passwords. The fix is done on the domain controller using Active Directory Users and Computers (ADUC) or PowerShell. Always follow your organization's identity verification policy before resetting anything.

## Symptoms

- "The user name or password is incorrect" at login
   ![Wrong password error on the sign-in screen](../../assets/screenshots/ad-password-reset-and-unlock/06-client-wrong-password.png)

- "The referenced account is currently locked out"
   ![Account locked out error on the sign-in screen](../../assets/screenshots/ad-password-reset-and-unlock/07-client-account-locked.png)

- User cannot sign in on any domain PC

## Environment

- Active Directory domain, Windows Server domain controller
- Technician has delegated rights to reset passwords and unlock accounts

## Quick checks

1. Verify the user's identity using the approved method (employee ID, manager approval or a call-back). Do not skip this.
2. Ask whether Caps Lock is on and which password they last used.
3. Ask if the same account is signed in on a phone, mapped drive or another PC with an old password. This is the most common cause of repeated lockouts.

## Resolution

### Using ADUC

1. On the domain controller or a management PC, open **Active Directory Users and Computers**.

2. Right-click the domain and choose **Find**, then search for the user name.
   ![Find the user in ADUC](../../assets/screenshots/ad-password-reset-and-unlock/01-aduc-find-user.png)

3. To **unlock**: open the user, go to the **Account** tab and tick **Unlock account**, then click **OK**.
   ![Unlock account checkbox on the Account tab](../../assets/screenshots/ad-password-reset-and-unlock/02-aduc-unlock-account.png)

**Note:** The **Unlock account** checkbox only appears when the account is actually locked out.

4. To **reset the password**: right-click the user, choose **Reset Password**, enter a temporary password, tick **User must change password at next logon**, and tick **Unlock the user's account** if it is locked.
   ![Reset Password window](../../assets/screenshots/ad-password-reset-and-unlock/03-aduc-reset-password.png)

5. Give the temporary password to the user through the approved secure channel.

### Using PowerShell

```powershell
# Unlock
Unlock-ADAccount -Identity kbhandari
![Unlock-ADAccount output](../../assets/screenshots/ad-password-reset-and-unlock/04-powershell-unlock.png)

# Reset the password and force a change at next logon
Set-ADAccountPassword -Identity kbhandari -Reset -NewPassword (Read-Host -AsSecureString "New password")
Set-ADUser -Identity kbhandari -ChangePasswordAtLogon $true
![Resetting the password with Set-ADAccountPassword](../../assets/screenshots/ad-password-reset-and-unlock/08-powershell-reset-password.png)

**Note:** These commands print nothing when they succeed. Only errors are shown.
```

> **Warning:** Never send passwords in plain text over chat or email. Follow your organization's policy.

**Expected result:** the user signs in with the temporary password and is asked to set a new one.
   ![Prompt to change the password at first sign-in](../../assets/screenshots/ad-password-reset-and-unlock/09-client-must-change-password.png)

## Verification

- Ask the user to sign in
- Check the account status:
  ```powershell
  Get-ADUser kbhandari -Properties LockedOut, PasswordLastSet | Select Name, LockedOut, PasswordLastSet
  ```
     ![Get-ADUser showing LockedOut as False](../../assets/screenshots/ad-password-reset-and-unlock/05-get-aduser-verify.png)
  `LockedOut` should be `False`.

## Escalate to L2 if

- The account locks again soon after unlocking (the source of the lockout needs to be traced on the domain controller, for example by looking for Event ID 4740 in the Security log)
- The account is an administrator or service account
- Many users are locked out at the same time
- The user cannot be verified

## Related articles

- [Escalation matrix and handoff note](../escalation-matrix.md)
