# Profwiz

Download latest version from Releases:       
https://github.com/wizmigr/Profwiz/releases/tag/v3.5

## Introduction

Profwiz is the executable used by User Profile Wizard to migrate an existing Windows user profile so that it can be used by a different account. The objective is to preserve the user environment while changing the Windows identity associated with it. This is useful during Active Directory domain migrations, workstation reassignment, transitions from local accounts to domain accounts, domain-to-workgroup changes, and migrations to Azure AD accounts.

The tool works with the profile already stored on the computer. During the interactive workflow, an administrator selects an existing profile, specifies the new account, and optionally changes computer membership. Windows profiles are tied to user security identifiers rather than only to visible usernames, so creating an account with the same name does not make it inherit the old profile. Profwiz handles the reassignment and related configuration for the selected scenario.

The Freeware Edition is intended for interactive workstation migration. It can join a computer to an on-premises domain, move a domain-joined computer into a workgroup when a local account is selected, and migrate a profile to an Azure AD identity after account mapping information has been prepared. It does not automate joining a device to Azure AD.

Run migrations from an administrative account other than the profile being reassigned. The affected user should be signed out so profile registry files and application data are not actively locked. A restart is part of normal completion and should be included in the maintenance window.

## Profile Selection and Migration Workflow

Profwiz begins by listing user profiles stored on the workstation together with their current account assignments and profile paths. Select the profile that the new account should use. The displayed account represents the identity currently assigned to the profile; it is not necessarily the identity for which the directory was originally created.

Enable `Show Unassigned Profiles` when the required profile is no longer attached to an active account. This can happen after an account has been deleted or after another profile has been assigned to the same user. Deleted accounts may appear only as a SID because Windows can no longer resolve the username. If the old domain is unavailable, use the profile path and the contents of the directory to identify the correct profile.

Unassigned profiles require additional verification. Windows can create a replacement profile when an existing profile is unreadable, leaving the damaged directory on disk. Directories such as `C:\Users\User.DOMAIN` may therefore represent recovery-created profiles. Check user files and expected application data before selecting such an entry.

When the selected profile belongs to a local account, Profwiz can disable or delete that account after migration. Disabling preserves a rollback option; deletion permanently removes the account.

On the account page, enter the target domain, Azure AD tenant, or local computer name, then specify the new username. Both simple names such as `JSmith` and UPN (User Principal Name) values such as `jsmith@corp.example` are accepted. `Set as default logon` controls whether the migrated identity becomes the workstation's default sign-in selection.

## Domain and Azure AD Configuration

Profwiz can combine profile reassignment with computer membership changes. When the workstation is not domain joined, or when a different domain is entered, `Join Domain` is selected automatically. Clear it if only the profile mapping should change. If a migration moves a computer between two domains with the same name, explicitly select `Join Domain` so the join operation is forced. Domain joining prompts for credentials that can add the computer.

`Join Workgroup` becomes available when the local computer name is selected and the workstation is domain joined. This supports a domain-to-local migration in which the profile is assigned to a local account while the computer leaves the domain.

Azure AD migration requires additional identity data. Profwiz needs the user's Azure Object ID, so the Freeware Edition uses `ForensiTAzureID.xml` as a local lookup file. `Save-AzureADUser.ps1` generates the file by querying the tenant through the Microsoft Graph PowerShell module and recording UPN, Object ID, and display name. If the Graph module must be installed, run the script with administrative privileges and follow the organization's PowerShell execution policy.

```xml
<ForensiTAzureID Name="tenant.onmicrosoft.com">
  <User>
    <UserPrincipalName>alex@tenant.onmicrosoft.com</UserPrincipalName>
    <ObjectId>00000000-0000-0000-0000-000000000000</ObjectId>
    <DisplayName>Alex Example</DisplayName>
  </User>
</ForensiTAzureID>
```

Keep the XML current so each UPN resolves to the intended Object ID. With Azure configuration present, the account page can populate the tenant name from `Profwiz.config` and select the Azure AD account type. The Freeware Edition can migrate the profile to that identity but cannot join the device to Azure AD; the join must be completed separately through Windows or a provisioning package.

## Post-Migration Validation and Troubleshooting

Configuration begins after the final account settings are confirmed. The progress window records each operation performed by Profwiz. Depending on the selected scenario, entries can include profile changes, a profile-folder rename scheduled for reboot, assignment of the new account to local groups, default-logon configuration, domain-controller discovery, Active Directory binding, and domain joining.

If a domain join is required, provide an account with suitable computer-join permissions when prompted. When processing finishes, use `Save Log` before closing the wizard if any stage reports an error. The saved progress output is useful for determining whether failure occurred during account resolution, local profile processing, domain communication, or computer membership changes. Finishing the wizard initiates a reboot.

After restart, sign in with the new identity and verify that Windows loaded the intended existing profile rather than creating a new or temporary one. Basic checks can be performed from PowerShell:

```powershell
whoami
whoami /user
$env:USERPROFILE
```

Confirm that the account is correct and that `$env:USERPROFILE` points to the expected retained directory. Then test access to user files, mapped drives, local groups, printers, browser data, application settings, and line-of-business software.

For domain migrations, also verify DNS resolution, domain membership, Group Policy processing, and security-group membership. Useful commands include:

```powershell
gpupdate /force
gpresult /r
whoami /groups
```

Certain credentials, tokens, certificates, VPN connections, or application secrets may still be linked to the previous security context and require users to authenticate again. If Windows creates an unintended profile, stop further activity and correct the profile assignment before copying or migrating data between folders.
