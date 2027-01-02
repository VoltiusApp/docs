---
icon: lucide/building-2
---

# Company sign-in

!!! info "Business"
    Company sign-in needs the team's Business plan on voltius.app. A self-hosted server uses its own provider instead, set by whoever runs the server.

Members sign in to Voltius with the accounts your company already manages, through any OpenID Connect provider: Microsoft Entra ID, Okta, Google Workspace, Keycloak, Authentik and others. SAML is not supported.

You need a Voltius version newer than 0.102.0, and the Owner role to change anything here. Signing in with the company works in the desktop app.

## Setting it up

Open **Members → Security → Company sign-in** and click **Set up**.

1. In your identity provider, create a confidential web application and allow the **Redirect address** the form shows.
2. Copy the application's details into the form:

    | Field | Meaning |
    |---|---|
    | Provider address | The issuer: the address in front of `/.well-known/openid-configuration`. It must use `https` and be reachable from the internet. |
    | Client ID, Client secret | From the application you just created. The secret is stored encrypted and never shown again. |
    | Name on the button | What people see, for example your company's name. Up to 40 characters. |

3. Click **Check and save**. Voltius contacts the provider before it saves.
4. Enter your email domain. Voltius shows a TXT record: add it where you manage the domain, then click **Check again**. It can take a few minutes.

You can add more domains. The provider can only sign in people whose address is in a verified domain, and a domain can belong to one team only. It must send each person's email address, through the `openid email` scopes. For Microsoft Entra ID, use the issuer with your tenant ID (`https://login.microsoftonline.com/<tenant ID>/v2.0`), not the one with `common`.

Keep the TXT record in place. Voltius looks it up again every 12 hours. If it is gone, the card says **Record missing**. After a week without it, the domain no longer counts and people can't sign in with it until you verify it again. If another team verifies the domain while the record is gone, you lose it at once. The [audit log](audit-logs.md) records both.

## Signing in

On the sign-in screen of the desktop app, people choose **Sign in with your company** and enter their work email. The browser opens your company's sign-in page.

!!! note "The company does not get the keys"
    Your provider proves who someone is. It can't open their vaults, and neither can you by resetting their password at the provider. On a new device, people still need their recovery key, their master password, or a device that is already signed in.

With **New people join by themselves** on, anyone who signs in this way joins the team as Member while a paid seat is free. Voltius never buys a seat for it. Without a free seat they wait in the [join requests](enrollment-tokens.md#join-requests), and so does anyone who left the team, was removed or was refused before. With the switch off, signing in doesn't add anyone: [invite](members.md#inviting) people first.

Someone who signed in to Voltius this way can take the company off their account with **Disconnect** in **Settings → Account**. That also ends their current company sign-in, so a vault that requires it closes.

## Requiring it

**Require company sign-in** keeps the team's vaults closed until the member has signed in through your company, and asks again after 1 day or 7 days. Before it turns on, Voltius says how many members have not signed in yet.

- It covers this team's vaults, its audit log and join requests, and starting, seeing or joining its shared terminals. Personal vaults and other teams are not affected.
- Owners always keep access, so a broken provider can't lock the team out.
- The sign-in counts for the person, on all their devices. On a phone, the vault shows a message: signing in on a computer opens it on the phone too.
- SSH sessions and shared terminals that are already open keep running when the sign-in runs out.
- Someone invited by name to a shared terminal can join without the company sign-in.
- Going from 7 days to 1 day applies at once and can close the vaults of members who signed in earlier.

!!! warning "Keep at least one domain verified"
    If the team loses its last verified domain, the requirement stays on but nobody can sign in with the company any more. Members are locked out one by one as their sign-ins run out. Owners keep access: verify the domain again or turn the requirement off. Below Business, only turning it off or removing the company sign-in helps.

When someone leaves the company, disabling their account at the provider closes the team's vaults for them once their last sign-in runs out. To stop access right away, [remove them from the team](members.md#removing). In both cases, change the credentials they have already seen.

!!! warning "Older app versions"
    Apps without company sign-in show "access revoked" for a closed vault, close open connections to its hosts and remove their local copy. Nothing is lost on the server: the vault comes back after the person signs in with a current version. Ask everyone to update before you turn the requirement on.

## Removing it

Open the card, click **Edit**, then **Remove**. People keep their accounts and their place in the team, and sign in with their recovery key or master password. A requirement that was on ends with it.

If the plan drops below Business, a requirement that is on stays in force. You can still turn settings off or remove the company sign-in, but not turn anything on or change the provider.

See also [Members](members.md) and [Team policy](team-policy.md).
