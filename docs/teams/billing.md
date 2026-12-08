---
icon: lucide/credit-card
---

# Billing

Subscriptions are handled by [Stripe](https://stripe.com/), which acts as reseller and merchant of record: VAT or sales tax is included where applicable. Manage yours from your account page at **[app.voltius.app](https://app.voltius.app)**, under **Current plan**. **Manage billing →** there opens Stripe's billing portal, where you can update your card, download invoices and cancel.

## Plans

See **[voltius.app/#pricing](https://voltius.app/#pricing)** for the current matrix.

## Upgrading

You can upgrade from Pro to Teams or Business, or from Teams to Business, on your account page. Before you confirm, it shows the exact prorated amount you will be charged today. Your renewal date and billing interval stay the same.

## Downgrading

You can switch to a lower plan from your account page. The change takes effect at your next renewal: you keep your current plan until then, and from that date you pay the lower price. The current period is not refunded.

Until that date you can undo the change with the **Keep** button shown on your current plan (for example **Keep Teams**). While a change is scheduled, upgrades and seat changes wait until you cancel it.

Switching to Pro removes your members' team access on that date.

## Seats

- Teams / Business are seat-based, with a minimum of 3 seats, and never fewer than your current number of members.
- Teams can be tried free for 14 days with up to 10 seats, no credit card. Buying requires at least 3 seats.
- Add seats from **Members → Invite → Buy seats** in the desktop app — the prorated charge is invoiced immediately — or change the seat count from your account page.
- Removing a member frees their seat for your next invite right away, but doesn't lower your bill: you keep paying for the seats you bought. To pay for fewer, lower the seat count (minimum 3, and not below your number of members); the change is prorated.
- Every member of a Teams or Business team gets that plan's personal paid features — cloud sync between their own devices, more than one vault, People and Link terminal sharing — for as long as the team's plan is active, without a Pro subscription of their own. Their account shows **Teams · through your seat in *team name***. If they also pay for their own Pro, both are listed, and **Manage billing →** only manages their own.
- Only the team's billing owner buys seats or converts a vault into a team vault; a seat doesn't give a member those powers.

## Invoices

**Manage billing →** on your account page opens Stripe's billing portal, which lists your invoices. Stripe emails them as well.

## Cancellation

On your account page, Pro has a **Cancel subscription** button, and **Resume subscription** until the period ends. For Teams and Business, cancel in Stripe's billing portal: **Manage billing →**, or **Cancel subscription** on the Free plan card. Either way, access continues until the period end. After expiry:

- Your Personal vault keeps working — it's local-first. Cloud sync needs Pro, so below Pro it stops. [Local network sync](../sync/local-network.md) between your own devices keeps working on every plan.
- Members who had the plan through their seat fall back to their own plan; their data stays. Cloud sync stops unless they have Pro of their own, and local network sync between their own devices keeps working.
- Team vaults you own stop working for every member: the server stops handing out their keys and syncing them. Team vaults are online-only, so there's no offline copy to fall back on.
- Terminal sharing through those vaults stops. A Pro account can still share one terminal by link or direct invite.
- The audit log stays readable to members allowed to view it.

## Self-host & save?

The Voltius server is AGPLv3 — see [Self-Hosting](../self-hosting/index.md). Business subscribers also get a [Commercial License Exception](../self-hosting/commercial-license.md).
