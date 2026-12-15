# Conditional access Baseline

This conditional access baseline is based on the Microsoft Conditional Access Baseline by Claus Jespersen. This one is slightly minimized and less difficult to understand but still protects almost everything you could wish for. Use this baseline to start off with and expend or modify where needed.

> [!TIP]
> There's no need to create policies, groups or named locations yourself. This can be done automated using Mick-K his [Intune Management tool](https://github.com/Micke-K/IntuneManagement). This is described in [Importing the baseline](#importing-the-baseline).


> [!IMPORTANT]
> Do not forget to add your break the glass/emergency access accounts to the exclusion group. When using this baseline that would be **CA-BreakGlassAccounts - Exclude**.

# Table of Contents
- [Conditional access Baseline](#conditional-access-baseline)
- [Table of Contents](#table-of-contents)
  - [Resources](#resources)
  - [Prerequisites](#prerequisites)
  - [Roadmap](#roadmap)
  - [Version history](#version-history)
  - [Changelog](#changelog)
    - [2024.6.1](#202461)
    - [2025.2.1](#202521)
    - [2025.2.2](#202522)
    - [2025.2.3](#202523)
    - [2026.2.1](#202621)
    - [2026.6.1](#202661)
    - [2026.12.1](#2026121)
  - [Persona's](#personas)
      - [Global](#global)
      - [Admins](#admins)
      - [Internals](#internals)
      - [Guests](#guests)
      - [Agents](#agents)
  - [Conditional access policies](#conditional-access-policies)
    - [CA000-Global-IdentityProtection-AnyApp-AnyPlatform-MFA](#ca000-global-identityprotection-anyapp-anyplatform-mfa)
    - [CA001-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-BLOCK-CountryWhitelist](#ca001-global-attacksurfacereduction-anyapp-anyplatform-block-countrywhitelist)
    - [CA002-Global-IdentityProtection-AnyApp-AnyPlatform-Block-LegacyAuthentication](#ca002-global-identityprotection-anyapp-anyplatform-block-legacyauthentication)
    - [CA003-Global-BaseProtection-RegisterOrJoin-AnyPlatform-MFA](#ca003-global-baseprotection-registerorjoin-anyplatform-mfa)
    - [CA004-Global-IdentityProtection-AnyApp-AnyPlatform-AuthenticationFlows](#ca004-global-identityprotection-anyapp-anyplatform-authenticationflows)
    - [CA005-Global-DataProtection-Office365-iOSenAndroid-ClientApps-Unmanaged-AppEnforcedRestrictions](#ca005-global-dataprotection-office365-iosenandroid-clientapps-unmanaged-appenforcedrestrictions)
    - [CA006-Global-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforceRestrictions](#ca006-global-dataprotection-office365-anyplatform-browser-unmanaged-appenforcerestrictions)
    - [CA007-Global-DataProtection-Windows365\&AVD-ContextBasedRedirection](#ca007-global-dataprotection-windows365avd-contextbasedredirection)
    - [CA100-Admins-IdentityProtection-AdminPortals-AnyPlatform-MFA](#ca100-admins-identityprotection-adminportals-anyplatform-mfa)
    - [CA101-Admins-IdentityProtection-AnyApp-AnyPlatform-MFA](#ca101-admins-identityprotection-anyapp-anyplatform-mfa)
    - [CA102-Admins-IdentityProtection-AllApps-AnyPlatform-SigninFrequency](#ca102-admins-identityprotection-allapps-anyplatform-signinfrequency)
    - [CA103-Admins-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser](#ca103-admins-identityprotection-allapps-anyplatform-persistentbrowser)
    - [CA104-Admins-IdentityProtection-AllApps-AnyPlatform-ContinuousAccessEvaluation](#ca104-admins-identityprotection-allapps-anyplatform-continuousaccessevaluation)
    - [CA105-Admins-IdentityProtection-AnyApp-AnyPlatform-PhishingResistantMFA](#ca105-admins-identityprotection-anyapp-anyplatform-phishingresistantmfa)
    - [CA200-Internals-IdentityProtection-AnyApp-AnyPlatform-MFA](#ca200-internals-identityprotection-anyapp-anyplatform-mfa)
    - [CA201-Internals-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskUser](#ca201-internals-identityprotection-anyapp-anyplatform-block-highriskuser)
    - [CA202-Internals-IdentityProtection-AllApps-WindowsMacOS-SigninFrequency-UnmanagedDevices](#ca202-internals-identityprotection-allapps-windowsmacos-signinfrequency-unmanageddevices)
    - [CA203-Internals-AppProtection-MicrosoftIntuneEnrollment-AnyPlatform-MFA](#ca203-internals-appprotection-microsoftintuneenrollment-anyplatform-mfa)
    - [CA204-Internals-AttackSurfaceReduction-AllApps-AnyPlatform-BlockUnknownPlatforms](#ca204-internals-attacksurfacereduction-allapps-anyplatform-blockunknownplatforms)
    - [CA205-Internals-BaseProtection-AnyApp-Windows-CompliantorAADHJ](#ca205-internals-baseprotection-anyapp-windows-compliantoraadhj)
    - [CA206-Internals-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser](#ca206-internals-identityprotection-allapps-anyplatform-persistentbrowser)
    - [CA207-Internals-AttackSurfaceReduction-SelectedApps-AnyPlatform-BLOCK](#ca207-internals-attacksurfacereduction-selectedapps-anyplatform-block)
    - [CA208-Internals-BaseProtection-AnyApp-MacOS-Compliant](#ca208-internals-baseprotection-anyapp-macos-compliant)
    - [CA209-Internals-IdentityProtection-AllApps-AnyPlatform-ContinuousAccessEvaluation](#ca209-internals-identityprotection-allapps-anyplatform-continuousaccessevaluation)
    - [CA210-Internals-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskSignIn](#ca210-internals-identityprotection-anyapp-anyplatform-block-highrisksignin)
    - [CA300-ServiceAccounts-IdentityProtection-AnyApp-AnyPlatform-MFA](#ca300-serviceaccounts-identityprotection-anyapp-anyplatform-mfa)
    - [CA301-ServiceAccounts-AttackSurfaceReduction-AllApps-AnyPlatform-BlockUntrustedLocations](#ca301-serviceaccounts-attacksurfacereduction-allapps-anyplatform-blockuntrustedlocations)
    - [CA400-GuestUsers-IdentityProtection-AnyApp-AnyPlatform-MFA](#ca400-guestusers-identityprotection-anyapp-anyplatform-mfa)
    - [CA401-GuestUsers-AttackSurfaceReduction-AllApps-AnyPlatform-BlockNonGuestAppAccess](#ca401-guestusers-attacksurfacereduction-allapps-anyplatform-blocknonguestappaccess)
    - [CA402-GuestUsers-IdentityProtection-AllApps-AnyPlatform-SigninFrequency](#ca402-guestusers-identityprotection-allapps-anyplatform-signinfrequency)
    - [CA403-GuestUsers-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser](#ca403-guestusers-identityprotection-allapps-anyplatform-persistentbrowser)
    - [CA404-GuestUsers-AttackSurfaceReduction-SelectedApps-AnyPlatform-BLOCK](#ca404-guestusers-attacksurfacereduction-selectedapps-anyplatform-block)
    - [CA501-Agents-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskAgent](#ca501-agents-identityprotection-anyapp-anyplatform-block-highriskagent)
    - [CA502-Agents-AttackSurfaceReduction-AllAgentIdentities-AllAgentResources-BLOCK](#ca502-agents-attacksurfacereduction-allagentidentities-allagentresources-block)
    - [CA503-Agents-BaseProtection-AllAgentUsers-AllResources-RequireCompliantDevice](#ca503-agents-baseprotection-allagentusers-allresources-requirecompliantdevice)
    - [CA504-Agents-IdentityProtection-AllAgentUsers-AllResources-BlockRiskyAgents](#ca504-agents-identityprotection-allagentusers-allresources-blockriskyagents)
    - [CA505-Agents-AttackSurfaceReduction-AllAgentUsers-AllResources-RequireCompliantNetWork](#ca505-agents-attacksurfacereduction-allagentusers-allresources-requirecompliantnetwork)
  - [Named locations](#named-locations)
  - [Considerations](#considerations)
  - [Troubleshooting](#troubleshooting)
  - [Importing the baseline](#importing-the-baseline)
    - [Option 1 - ConditionalAccessBaseline Importer](#option-1---conditionalaccessbaseline-importer)
    - [Option 2 - IntuneManagementTool](#option-2---intunemanagementtool)
      - [Setup IntuneManagement](#setup-intunemanagement)
      - [Import the configuration](#import-the-configuration)




## Resources
➡ Microsoft Learn: https://learn.microsoft.com/en-us/azure/architecture/guide/security/conditional-access-framework

➡ Framework documentation by Claus Jespersen: https://github.com/microsoft/ConditionalAccessforZeroTrustResources/blob/main/ConditionalAccessGovernanceAndPrinciplesforZeroTrust%20October%202023.pdf

➡ Framework resources: https://github.com/microsoft/ConditionalAccessforZeroTrustResources

➡ idPowerToys for CA documentation: https://idpowertoys.merill.net/

## Prerequisites
* Security Defaults must be disabled before importing Conditional Access policies.
* Make sure **Microsoft Intune Enrollment** (App id: d4ebce55-015a-49b5-a083-c84d1797ae8c) app exists in your tenant. Otherwise, create manually by using `New-MgServicePrincipal -AppId d4ebce55-015a-49b5-a083-c84d1797ae8c`

## Roadmap
* Feedback and enhancement requests can be provided by opening a repository issue.

## Version history
| Version nr | Release date |
| -------- | -------- |
| 2024.4.1 | Released 10-04-2024 |
| 2024.6.1 | Released 26-06-2024 |
| 2025.2.1 | Released 01-02-2025 |
| 2025.2.2 | Released 06-02-2025 |
| 2025.2.3 | Released 13-02-2025 |
| 2026.2.1 | Released 13-02-2026 |
| 2026.6.1 | Released 12-06-2026 |
| 2026.12.1 | Released 16-12-2026 |


## Changelog
### 2024.6.1
* CA208: Added this policy to require MacOS device compliance 
* CA207: Added this policy to explicitly block certain apps on any platform for the internals persona.
* CA404: Added this policy to explicitly block certain apps on any platform for the guest persona.
* CA103: Added this policy to have never persistent browser sessions on any platform for admins persona
* CA206: Added this policy to have never persistent browser sessions on any platform for internals persona
* CA403: Added this policy to have never persistent browser sessions on any platform for admins persona
* CA006: Added this policy to require App Protection for iOS and Android devices when accessing Exchange Online and SharePoint Online.
* CA100: Added a few Admin roles to require MFA.
* CA101: Added a few Admin roles to require MFA.

### 2025.2.1
* CA104: Added Continuous Access Evaluation for admins
* CA105: Added Phishing Resistant MFA for admins
* CA209: Added Continuous Access Evaluation for internals

### 2025.2.2
* CA206: Wrong exclusion group was assigned. Has been fixed.

### 2025.2.3
* CA201: Policy contained Signin Risk and User Risk in a single policy. Now separated into CA201 and CA210
* CA210: Separated (new) policy for Signin Risk

### 2026.2.1
* CA501: Template policy for High Risk Agents adopted into the framework.
* CA005: Modified policy from **Require approved client app** to **RequireAppProtection** as this is being retired per March 2026.

### 2026.6.1
* CA100/CA105: Admin persona's have been updated to include additional administrator roles: Agent ID Administrator, Agent Registry Administrator, AI Administrator, Entra Backup admin, Windows 365 Administrator, Microsoft 365 Backup Admin, Dragon Admin
* CA502: New Conditional Access policy introduced to block all agent identities, except those explicitly excluded.
* CA503: New Conditional Access policy introduced to require agent user identities to access resources only from compliant devices.
* CA504: New Conditional Access policy introduced to block all risky agent user identities with a medium or high risk level.
* CA505: New Conditional Access policy introduced to block agent user sessions from all locations except Global Secure Access Network.
    
### 2026.12.1
* CA007: Added Context Based Redirection. Requires compliant devices for redirection configuration (Clipboard, Storage, Printer, USB Devices)

## Persona's

#### Global
Global is a persona/placeholder for policies that are general 
in nature or do not only apply to one persona. So it is used 
to define policies that apply to all personas or don't apply to 
one specific persona. The reason for having this persona is to 
be able to have a model where we can protect all relevant 
scenarios. It should be used to hold policies that apply to all 
users or policies that enforce protection on scenarios not 
covered by policies for other personas

#### Admins
We define admins in this context as any non-guest identity 
(cloud or synced) that have any Azure AD or other Microsoft 
365 admin Role (like in MDCA, Exchange, Defender for 
Endpoints or Compliance). As guests who have such roles are 
covered in a separate persona, guests are excluded from this 
persona.

#### Internals
Internals cover all users who have an AD account synced to 
Azure AD who are employees of the company and work in a 
standard end-user role.

#### Guests
Guests holds all users who have an Azure AD guest account 
that has been invited into the customer tenant

#### Agents
Agents covers all agent related resources which can be managed through Conditional Access

**Note:** Conditional Access for agents requires Microsoft Entra ID P1 or P2 and a Microsoft Agent 365 license for each user. Enforcement of Agent 365 licensing is coming soon.


## Conditional access policies

### CA000-Global-IdentityProtection-AnyApp-AnyPlatform-MFA

This policy requires MFA for all cloud apps, from every platform. It captures all authentications in scope not captured by other MFA policies.

![CA000](./Images/CA000.png)

### CA001-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-BLOCK-CountryWhitelist

This policy blocks all countries, to all cloud apps, from every platform except for the countries configured in the named location **ALLOWED COUNTRIES**. This named location is excluded in this policy.

> [!IMPORTANT]
> Modify the named location with your approved countries. By default only Belgium, Luxembourgh and Netherlands are allowed to have access from.

![CA001](./Images/CA001.png)

### CA002-Global-IdentityProtection-AnyApp-AnyPlatform-Block-LegacyAuthentication

This policy blocks legacy authentication for all users, to all cloud apps, from any platform.

![CA002](./Images/CA002.png)

### CA003-Global-BaseProtection-RegisterOrJoin-AnyPlatform-MFA

This policy requires MFA for all users, to register or join a device to your tenant/environment.

> [!TIP]
> Make sure to disable *Require Multifactor Authentication to register or join devices with Microsoft Entra*. This can be found under https://portal.azure.com -> Entra ID -> Devices -> Device settings.

![CA003](./Images/CA003.png)

### CA004-Global-IdentityProtection-AnyApp-AnyPlatform-AuthenticationFlows

This policy prevents all users from transfering authentication flows from PC to mobile for example. This feature is currently in preview.

![CA004](./Images/CA004.png)

### CA005-Global-DataProtection-Office365-iOSenAndroid-ClientApps-Unmanaged-AppEnforcedRestrictions

This policyrequires App Enforced Restrictions on unmanaged devices.

![CA005](./Images/CA005v2.png)

### CA006-Global-DataProtection-Office365-AnyPlatform-Browser-Unmanaged-AppEnforceRestrictions

This policy applies App Enforced Restrictions to browser sessions for Exchange Online and SharePoint Online on any platform, for all users except the CA006 exclusion group. Devices that are both compliant and corporate owned are excluded with a device filter (`device.isCompliant -eq True -and device.deviceOwnership -eq "Company"`), so the restrictions only apply to unmanaged devices. The App Enforced Restrictions themselves (for example limited, web-only access without downloads) are configured in Exchange Online and SharePoint Online; see [Use application enforced restrictions to protect access from unmanaged devices](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-app-enforced-restrictions).

![CA006](./Images/CA006-v2.png)

### CA007-Global-DataProtection-Windows365&AVD-ContextBasedRedirection

Context-based redirection dynamically allows or restricts clipboard, drive, printer, and USB redirection in Windows 365 based on Conditional Access conditions such as device compliance, user identity, and network location. This policy requires the local device to be marked as compliant. see [Context Based Redirection](https://learn.microsoft.com/en-us/windows-365/enterprise/context-based-redirections?tabs=windows-365).

![CA007](./Images/CA007.png)

### CA100-Admins-IdentityProtection-AdminPortals-AnyPlatform-MFA

This policy requires MFA for certain admin roles when they access the access Admin Portals. This one is designed on the principle that admin roles are only assigned to admin accounts! **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

![CA100](./Images/CA100.png)

### CA101-Admins-IdentityProtection-AnyApp-AnyPlatform-MFA

This policy requires MFA for certain admin roles when they access the any cloud app. This one is designed on the principle that admin roles are only assigned to admin accounts! **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

![CA101](./Images/CA101.png)

### CA102-Admins-IdentityProtection-AllApps-AnyPlatform-SigninFrequency

This policy sets a Sign-in frequency for certain admin roles to a maximum of 12 hours. Admins need to re-authenticate of logon after 12 hours. **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

> [!NOTE]
> Some organizations assign key roles to their primary identity (which is not ideal), leading to frequent forced sign-ins. It's recommended to assign additional roles based on your personal requirements instead.

![CA102](./Images/CA102.png)

### CA103-Admins-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser

This policy prevents having persistent browser sessions for admins from every device. **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

![CA103](./Images/CA103.png)

### CA104-Admins-IdentityProtection-AllApps-AnyPlatform-ContinuousAccessEvaluation

This policy allows Microsoft Entra ID to re-evaluate a user's access to resources in near real-time, rather than waiting for the typical token expiration time (which could be up to an hour). Read the Microsoft documentation here: https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation#conditional-access-policy-evaluation-preview. **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

> [!IMPORTANT]
> This CA rule cannot be created in Report-only mode. Supported modes are **ON** or **OFF**.

![CA104](./Images/CA104.png)

### CA105-Admins-IdentityProtection-AnyApp-AnyPlatform-PhishingResistantMFA

This policy requires Phishing Resistant MFA for admins. It does exclude Microsoft Graph Command Line Tools (cause i needed it) but you are free to remove it from your policy. It's slightly different from the Template policy. We also include Global Reader and Intune Administrators into the admin role selection. **Note:** Review the chosen Admin Roles. It could be advantageous to include additional admin roles according to your specific tenant, usage, or security requirements.

![CA105](./Images/CA105.png)

### CA200-Internals-IdentityProtection-AnyApp-AnyPlatform-MFA

This policy requires MFA for all internal identities, for all cloud applications, from any platform.


> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA200](./Images/CA200.png)

### CA201-Internals-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskUser

This policy blocks all internal users which have a **high risk** (user risk) status, to all cloud apps, from all platforms.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA201](./Images/CA201.png)

### CA202-Internals-IdentityProtection-AllApps-WindowsMacOS-SigninFrequency-UnmanagedDevices

This policy sets a Sign-in frequency to a maximum of 12 hours for internals, to all cloud apps, using unmanaged Windows or MacOS devices.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA202](./Images/CA202.png)

### CA203-Internals-AppProtection-MicrosoftIntuneEnrollment-AnyPlatform-MFA

This policy requires MFA for internals when enrolling their devices in Intune.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

> [!IMPORTANT]
> Autopilot Device Preparation (v2) enrollment can fail under this policy, resulting in devices getting stuck during OOBE. This happens because the automated enrollment process is unable to fulfill the MFA requirement. To avoid this issue, add Autopilot Device Preparation users to the exclusion group for this policy.

![CA203](./Images/CA203.png)

### CA204-Internals-AttackSurfaceReduction-AllApps-AnyPlatform-BlockUnknownPlatforms

This policy blocks unknown/unsupported device platforms for internals.

> [!NOTE]
> Currently only Windows, MacOS, Android and iOS are supported. If (for example) Linux or Windows Phone is allowed you need to modify the policy.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA204](./Images/CA204.png)

### CA205-Internals-BaseProtection-AnyApp-Windows-CompliantorAADHJ

This policy requires internals to make use of a Windows device that is compliant or AADHJ (Azure AD Hybrid Joined / Entra ID Hybrid Joined) while accessing any cloud app.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA205](./Images/CA205.png)

### CA206-Internals-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser

This policy prevents having persistent browser sessions for internals from unmanaged devices. Managed and compliant devices are excluded from the policy.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA206](./Images/CA206.png)

### CA207-Internals-AttackSurfaceReduction-SelectedApps-AnyPlatform-BLOCK

This policy prevents internals from accessing specific apps. In this example i've blocked a random app. You should review the included and excluded apps. Excluding office 365 is not necessary if its not included. This is just an example. 

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA207](./Images/CA207.png)

### CA208-Internals-BaseProtection-AnyApp-MacOS-Compliant

This policy requires MacOS devices to be compliant for internals.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA208](./Images/CA208.png)

### CA209-Internals-IdentityProtection-AllApps-AnyPlatform-ContinuousAccessEvaluation

This policy allows Microsoft Entra ID to re-evaluate a user's access to resources in near real-time, rather than waiting for the typical token expiration time (which could be up to an hour). Read the Microsoft documentation here: https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation#conditional-access-policy-evaluation-preview.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

> [!IMPORTANT]
> This CA rule cannot be created in Report-only mode. Supported modes are **ON** or **OFF**.

![CA209](./Images/CA209.png)

### CA210-Internals-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskSignIn

This policy blocks all internal users which have a **high risk** (signin risk) status, to all cloud apps, from all platforms.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA210](./Images/CA210.png)

### CA300-ServiceAccounts-IdentityProtection-AnyApp-AnyPlatform-MFA

This policy requires ServiceAccounts to use MFA, from any platform when accessing any cloud app.

> [!IMPORTANT]
> Verify the included group(s) and/or add your custom groups which have all internals in it. APP_Microsoft365_E5 is added as an example.

![CA300](./Images/CA300.png)

### CA301-ServiceAccounts-AttackSurfaceReduction-AllApps-AnyPlatform-BlockUntrustedLocations

This policy prevents service accounts from logging in from untrusted countries.

> [!IMPORTANT]
> Verify the Named Location which is part of this policy. Add or Remove countries from the imported Named Location.

![CA301](./Images/CA301.png)

### CA400-GuestUsers-IdentityProtection-AnyApp-AnyPlatform-MFA

This policy requires guest to use MFA, from any platform when accessing any cloud app.

![CA400](./Images/CA400.png)

### CA401-GuestUsers-AttackSurfaceReduction-AllApps-AnyPlatform-BlockNonGuestAppAccess

This policy blocks access for guests to all cloud apps (except for those excluded), from any device.

> [!IMPORTANT]
> Make sure to exclude additional cloud apps if any guest needs access to these apps.

> [!NOTE]
> If you're not working with an MSP (Microsoft Partner) that requires access to your tenant, you can also block "Service Provider Users."

![CA401](./Images/CA401.png)

### CA402-GuestUsers-IdentityProtection-AllApps-AnyPlatform-SigninFrequency

This policy sets a Sign-in frequency to a maximum of 12 hours for guests, to all cloud apps, using any device.

![CA402](./Images/CA402.png)

### CA403-GuestUsers-IdentityProtection-AllApps-AnyPlatform-PersistentBrowser

This policy prevents guest from having persistent browser sessions.

![CA403](./Images/CA403.png)

### CA404-GuestUsers-AttackSurfaceReduction-SelectedApps-AnyPlatform-BLOCK

This policy prevents guests from accessing specific apps. In this example i've blocked a random app. You should review the included and excluded apps. Excluding office 365 is not necessary if its not included. This is just an example. 

![CA404](./Images/CA404.png)

### CA501-Agents-IdentityProtection-AnyApp-AnyPlatform-BLOCK-HighRiskAgent

This policy blocks agent identities with a high risk level from accessing resources in your tenant.
Learn more: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-autonomous-agents?tabs=use-the-enhanced-object-picker#block-high-risk-agents-from-accessing-organizational-resources

![CA501](./Images/CA501.png)

> [!NOTE]
> A Microsoft Agent 365 or Microsoft 365 E7 license is required to edit or import this policy!

### CA502-Agents-AttackSurfaceReduction-AllAgentIdentities-AllAgentResources-BLOCK

By default, this policy prevents all agent identities from being used. Only agents that have been specifically excluded (approved) are allowed to be used.
Learn more: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-autonomous-agents?tabs=use-the-enhanced-object-picker#create-conditional-access-policy-using-the-enhanced-object-picker

> [!NOTE]
> A Microsoft Agent 365 or Microsoft 365 E7 license is required to edit or import this policy!

### CA503-Agents-BaseProtection-AllAgentUsers-AllResources-RequireCompliantDevice

Certain autonomous agents are computer-based. They function within a desktop environment to carry out tasks, much like a human user engaging with software. Therefore, it is necessary for the device to meet compliance standards as a security precaution.
Learn more: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-autonomous-agents?tabs=use-the-enhanced-object-picker#require-a-compliant-device-for-agents-user-accounts

> [!NOTE]
> A Microsoft Agent 365 or Microsoft 365 E7 license is required to edit or import this policy!

### CA504-Agents-IdentityProtection-AllAgentUsers-AllResources-BlockRiskyAgents

This policy blocks autonomous agents operating as users when Microsoft Entra ID Protection detects medium or high risk.
Learn more: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-autonomous-agents?tabs=use-the-enhanced-object-picker#block-risky-agents-user-accounts

> [!NOTE]
> A Microsoft Agent 365 or Microsoft 365 E7 license is required to edit or import this policy!

### CA505-Agents-AttackSurfaceReduction-AllAgentUsers-AllResources-RequireCompliantNetWork

This policy blocks agent user sessions from all locations except those compliant with the Global Secure Access network. Consider whether this is feasible in your environment.
Learn more: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-autonomous-agents?tabs=use-the-enhanced-object-picker#require-a-compliant-network-for-agents-user-accounts

> [!NOTE]
> A Microsoft Agent 365 or Microsoft 365 E7 license is required to edit or import this policy!

## Named locations

| Name | Location type | Assigned to policy |
| -------- | -------- | -------- |
| ALLOWED COUNTRIES | Countries (IP) | CA001-Global-AttackSurfaceReduction-AnyApp-AnyPlatform-BLOCK-CountryWhitelist |
| ALLOWED COUNTRIES - SERVICE ACCOUNTS | Countries (IP) | CA301-ServiceAccounts-AttackSurfaceReduction-AllApps-AnyPlatform-BlockUntr|

## Considerations
1. You might want to remove the "CA - BreakGlassAccounts - Exclude" group from Admin MFA policies (CA101, CA102) if they use MFA and/or only exclude 1 single BreakGlass account.

## Troubleshooting

1. If you encounter an error when importing policies CA203/CA205/CA208, it may be due to the absence of the "Microsoft Intune Enrollment" app in your tenant. To resolve this, recreate it using PowerShell with the following commands:
```
  Connect-MgGraph
  New-MgServicePrincipal -AppId d4ebce55-015a-49b5-a083-c84d1797ae8c
```

2. Error: Policy contains invalid applications: ServicePrincipalNotFound. Some ServicePrincipals might be missing in your tenant. You can manually create these by using `New-MgServicePrincipal -AppId *****-*****-******` |

3. Windows first sign-in restore fails with error _You can’t get there from here. This application contains sensitive information and can only be accessed from devices or client applications that meet management compliance policy._. This is blocked by policy CA205 (CA205-Internals-BaseProtection-AnyApp-Windows-CompliantorAADHJ). Add an exclusion for **Microsoft Activity Feed Service** (d32c68ad-72d2-4acb-a0c7-46bb2cf93873) in this policy.

## Importing the baseline

### Option 1 - ConditionalAccessBaseline Importer


> [!Note]
> The tool is intended as a simple, one-time deployment method. After deploying the baseline, consider removing the Enterprise App from your tenant. If you prefer an offline deployment method choose option 2 instead. Please keep in mind that this is a web app and use it on your own risk. 

* **Step 1**: Open the Conditional Access web app: https://conditionalaccess.joeyverlinden.com/.
* **Step 2**: Click **Deploy Conditional Access Baseline**.
* **Step 3**: Sign in with an Entra ID account that has sufficient permissions (for example, Conditional Access Administrator). Grant approval for the necessary permissions.
* **Step 4**: Select the policies you want to deploy. If you are applying updates, select only the updated policies (see changelog). For a new implementation, select all policies.
* **Step 5**: Click **Deploy Baseline**.

![Importer1](./Images/Importer1.png)

![Importer2](./Images/Importer2.png)

After deployment is completed, all policies are available in the Entra ID Admin Center and Azure portal.

### Option 2 - IntuneManagementTool

These PowerShell scripts are using Microsoft Authentication Library (MSAL), Microsoft Graph APIs and Azure Management APIs to manage objects in Intune and Azure. The scripts has a simple WPF UI and it supports operations like Export, Import, Copy, Download, Compare etc.

This makes it easy to backup or clone a complete Intune environment. The scripts can export and import objects including assignments and support import/export between tenants. The scripts will create a migration table during export and use that for importing assignments in other environments. It will create missing groups in the target environment during import. Group information like name, description and type will be imported based on the exported group e.g. dynamic groups are supported. There will be one json file for each group in the export folder.

The script also support dependencies e.g. an App Protection is depending on an App, Policy Sets are depending on Compliance Policies, objects has Scope Tags etc. Dependency support requires exported json files and that the dependency objects are imported in the environment. The script uses the exported json files to get the Id and name's of the exported object and uses that information and updates Id's before import an object from a json file. The Bulk Import form shows the import order of the objects. The objects with the lowest order number will be imported first.

![IntuneManagement1](./Images/IntuneManagement1.png)

> [!TIP]
> The following tool is used: https://github.com/Micke-K/IntuneManagement. Always download the lastest version before importing or exporting data.

#### Setup IntuneManagement

Start by downloading the files in GitHub. Extract the Github repo somewhere on your device. For example: *C:\Intune\IntuneManagement*.

![IntuneManagement2](./Images/IntuneManagement2.png)

Unblock all .cmd/.ps1/.psd files with the following PowerShell command.

```
Get-ChildItem -Path "C:\Intune\IntuneManagement\" -File -Recurse | Unblock-File
```

Start the IntuneManagementTool
```
cd C:\Intune\IntuneManagement\
.\Start-IntuneManagement.ps1
```

Start by authenticating to your tenant with the profile icon in the top right.

![IntuneManagement3](./Images/IntuneManagement3.png)

In the modern authentication window that pops up, sign in with an account that has appropriate permissions, if unsure use Global Administrator. After sign-in you will be prompted to accept permissions for Microsoft Intune PowerShell, **DO NOT** tick the box to consent on behalf of your organisation.

![IntuneManagement4](./Images/IntuneManagement4.png)

It's likely the first time you do this you'll still see you don't have access to the settings, you'll know this as the menu on the left-hand side will have all text in red, like so.

![IntuneManagement5](./Images/IntuneManagement5.png)

From here, select the profile icon in the top right corner and then Request Consent again.

![IntuneManagement6](./Images/IntuneManagement6.png)

Go ahead and accept the popup again, this should clear all the red text on the left hand-side. **DO NOT** tick the box to consent on behalf of your organisation.

![IntuneManagement7](./Images/IntuneManagement7.png)

Now we can start importing, exporting, or comparing tenant configurations. 

#### Import the configuration

1: Click on **Bulk** -> **Import**

![IntuneManagement8](./Images/IntuneManagement8.png)

2: Select the folder where you stored the conditional access policies.

3: Decide if you want to import all the assignments or assign all policies yourself.

4: Set "Conditional Access State" to **Off** or **Report-only**. Don't forget to enable these later! This should be done after MFA is setup for an Global Admin account and (if required) a Break the Glass account is created.

5: Click **Import**

![IntuneManagement9](./Images/IntuneManagement9.png)

Once the importing is complete, all policies will be available for you to modify and/or enable them.

> [!CAUTION]
> Be careful activating the policies! Make sure you have decent exclusions and/or a break the glass account in place. Enable the policies one by one or start with report-only.

![CA Policies](./Images/image2.png)
