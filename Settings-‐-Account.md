Use Account to edit your profile, review subscription access, choose your age-access preference, or erase your account.

## Profile Information

### Avatar

Your avatar is the photo beside your name. By default, Concord Voice makes one from your username's first initial and your current color scheme. Free accounts can upload a PNG, JPEG, or WebP image up to 5 MiB.

### Profile Banner

Your banner is the wide image across the top of your profile. Free accounts can upload a PNG, JPEG, or WebP image up to 5 MiB.

### Username

Your username is the stable name people use to identify you. A cooldown applies after you change it. Your account shows when you can change it again. Your display name gives you something you can change in the meantime.

#### Why time-gate and limit username changes?

A cooldown limits how often someone can switch usernames, which makes rapid impersonation harder.
It is one layer in a broader abuse-prevention system.

### Display Name

You can change your display name at any time, even while your username is on cooldown. People see it in messages, calls, and member lists. Your username stays on your profile.

### About

A short space to tell people about yourself. Please be nice.

### Links

A way to connect to people off-platform. You can share links to your social media, GitHub, and more!

> These links are not vetted, so please use them at your own risk. If something doesn't look familiar or trustworthy, don't click it!

## Subscription

Open **Settings → Account → Subscription** to review your current access in one compact summary.
The summary shows confirmed access, such as Sonic or Supersonic, and any available status details.
If the client cannot confirm your access, use **Retry**. A failed read does not confirm a new plan.

### View benefits

Open **View benefits** to see the available features. Close it when you only need the summary.

### Redeem a code

If you have a code from Concord Voice, enter it under **Redeem a code**.
Submit the code and check the result before assuming your access changed.

### When billing controls appear

Your service decides whether it offers billing. A supported shell and an account eligible to purchase can show **Choose a plan**.
Select **Monthly** or **Yearly** to compare the prices this service returns. The purchase button opens checkout.
An existing paying account can see **Manage subscription** for its payment method, plan and invoices.
A member using a friend's Wing seat must leave that Wing before buying a separate plan.

When the page shows **Compare planned options**, the link opens the [product comparison](https://concordvoice.com/compare/).
That link alone does not offer checkout. A self-hosted service can provide premium features through its server policy.

Password changes now live under [Security → Change Password](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Security#change-password).

## NSFW Content Access

Your device checks the birthday you enter and sends signed age-eligibility results, not the date itself. Check the date before you confirm. A result under 16 disables the account and ends its sessions. Ages 16–17 cannot turn on the NSFW preference. Adults can save that preference. NSFW-marked channels are not available yet.

### I'm worried about sharing my personal data, like Date of Birth

Completely understandable! You do not need to enter a birth date to create an account or use ordinary channels. If you choose to enter one for this setting, your device checks it locally. The server stores two signed yes/no results: whether you meet the account's minimum age and whether you are old enough for NSFW access. It does not store your birthday.

Concord Voice cannot read end-to-end encrypted message, attachment, voice, or video contents in transit. The service still handles delivery metadata, and server owners and moderators manage their communities.

Read [how Concord Voice checks age without storing your birthday](https://concordvoice.com/blog/proving-youre-old-enough-without-proving-who-you-are/) for more detail.

#### No, show me the code!

You can find the specific code that manages the DoB functionality in the following files:

* [NsfwContentGate.tsx](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Settings/NsfwContentGate.tsx#L39)
* [evaluateAge.ts](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/ageClaim/evaluateAge.ts#L18)
* [ageClaimService.ts](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/ageClaim/ageClaimService.ts#L95)
* [age/handler.go](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/age/handler.go#L66)
* [table schema - migration 000069](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/migrations/000069_age_verification.up.sql#L8) _(this number was a WILDLY ironic coincidence, I swear)_

## Danger Zone

**Erase account** permanently erases the account on the selected service. It can affect direct conversations and servers you own.
If a server should continue under another owner, transfer it first. Review each listed multi-member server and acknowledge the impact.

The button stays unavailable until Concord loads the owned-server list and you acknowledge the listed servers.
The confirmation asks you to prove your identity. If Concord asks for an email link, return through that link and review the acknowledgements again.
**Cancel** leaves the account in place. For a lost device, use **Security → Active Sessions** to revoke its session instead.
