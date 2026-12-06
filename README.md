# v.ps refund policy: what you actually get back within 14 days, the 11 cases that void it, and which plan to buy if you want an exit (full price table)

V.PS gives you 14 calendar days from the conclusion of the contract to back out of a VPS order, and the refund is prorated. You get back what you paid minus the days you already used, and the money can take up to 30 days to arrive. It is not a full refund, and 11 listed situations void the right completely, including one that catches a lot of buyers in China: an IP that is blocked by the Great Firewall when you file.

Below is how the calculation works, every exclusion with its practical consequence, the order you should do things in during the window, and the full starting-price table for all six V.PS product lines. There is also a conflict between the €8 IP swap and the refund clause that is worth knowing before you touch anything.

> **Quick pick:** most readers should start on Cloud KVM at €6.95/month for the 10-city footprint, or Performance at €15.95/month in Frankfurt (€59.95/month in Tokyo or Singapore) if you need the contractually committed China-optimised IPv4 route. If you want to keep the refund option, pay by card or PayPal and keep traffic under 10 GB until you have decided.
>
> 👉 [See all six V.PS product lines and current prices](https://vps.hosting/products/?affid=2751)

## Every V.PS product line and starting price

V.PS runs six families across 11 cities. The official pricing page publishes only the entry price for each line, so treat the numbers below as starting points, with final configuration and pricing on the order page.

| Product line | Starting price and billing | Cities | What you are paying for | Order |
| --- | --- | --- | --- | --- |
| Performance KVM | €15.95/mo (Frankfurt); €59.95/mo (Tokyo, Singapore) | 3 | Contractually committed China-optimised routing, IPv4 only; 2 backup slots; highest CPU hourly cap of the six lines | [ Pick Performance](https://vps.hosting/?affid=2751) |
| Edge KVM | from €8.95/mo | 2 | Asian edge nodes; 1 backup slot; upstream changes are restricted but China optimisation is not promised | [ Pick Edge](https://vps.hosting/?affid=2751) |
| Cloud KVM | from €6.95/mo | 10 | General purpose, widest city coverage, no backups included | [ Pick Cloud](https://vps.hosting/?affid=2751) |
| Storage KVM | from €6.95/mo | 1 | High-capacity HDD storage in Amsterdam | [ Pick Storage](https://vps.hosting/?affid=2751) |
| Mini KVM | €39.95/yr (Tokyo only); €49.95/yr elsewhere | 4 | Small annual-plan instances | [ Pick Mini](https://vps.hosting/?affid=2751) |
| Nano KVM | from €9.95/yr | 2 | Lowest-cost instances for monitoring and testing | [ Pick Nano](https://vps.hosting/?affid=2751) |

All prices are in EUR. VPS products bill monthly, except Mini and Nano, which are annual. CPU is capped on an hourly average basis at roughly 20% to 40% of a single core depending on the line and plan size, so short bursts to 100% are fine but sustained load is not.

Two cautions on the table. The official pricing page shows only "Start at €6.95 a month" plus the deploy button, so the exact plan list, RAM tiers and per-city availability have to be read on the order page rather than taken from any third-party table. And the dollar prices you see on review sites are third-party conversions of annual plans divided by twelve, not official USD pricing; do not mix them with the EUR monthly figures.

## How the 14-day refund is actually calculated

The terms say the refund is the amount you paid less a charge for the days the service was used. A monthly Cloud plan at €6.95 cancelled after five days returns roughly the unused 25 days, not the full €6.95. Annual plans work on the same principle applied to the unused portion.

The clock runs from when the contract is concluded online, so treat the order date as day zero rather than the day you get around to benchmarking. V.PS commits to issuing the refund within 30 days of receiving the withdrawal notice, which is the outside limit, not a promise of same-week processing.

Cancelling is a separate action from refunding. Terminating the service in the client portal stops it renewing at the end of the cycle. To get money back you have to request it, and the official pricing page points you at a ticket for that. Do both: terminate, then open the ticket stating that you are exercising the 14-day withdrawal right and asking for the prorated amount.

One more route exists in the terms. If V.PS changes the agreement, it publishes the new terms at least 30 days before they take effect, and you can terminate inside that window and receive the unused portion back. That is a separate mechanism from the 14-day policy and does not depend on the exclusions below.

## The 11 exclusions, and what each one costs you

Both the pricing page and the terms list the same 11 cases. The order below follows the official list.

| # | Situation | What it means in practice | How to avoid it |
| --- | --- | --- | --- |
| 1 | A refund has already been issued on your account | One refund per account, for its lifetime | Spend the window on the plan you actually intend to keep, not a throwaway test order |
| 2 | More than 10 GB of transfer used | A speed-test afternoon can end your refund right | Watch the usage meter; use Looking Glass and small transfers instead of full download tests |
| 3 | An active BGP or IX service is attached | Adding either one kills eligibility | Do not order BGP or IX until you have decided to stay |
| 4 | The service was transferred in from another customer | Second-hand services are not refundable | Buy new if you might want out |
| 5 | You transferred the service out to another account | Pushing it away ends the refund path | Do not push before the window closes |
| 6 | An abuse report exists, or the IP is on a blocklist, including the GFW | Blocked at the time of the request means no refund | Check the IP against blocklists in the first hour |
| 7 | You requested an IP replacement | May void the refund; whether the free first swap counts is not stated | Ask support in writing before swapping |
| 8 | Paid in cryptocurrency | Non-refundable, full stop | Pay by card or PayPal |
| 9 | Paid by bank transfer | Non-refundable, full stop | Same |
| 10 | The invoice is a renewal | The 14-day policy covers new orders only | Decide before the first renewal date |
| 11 | Bought at a discount in a flash sale | Promotional stock is final sale | Assume a Black Friday purchase has no exit |

Rows 2, 6, 7, 8, 9 and 11 are the ones that actually bite. The rest require you to do something unusual, like attaching BGP or pushing the server to another account, before they apply.

## The trap nobody mentions: a blocked IP and the €8 swap

The Great Firewall is named explicitly as a qualifying blocklist in both the pricing page and the terms. For a buyer in mainland China, receiving an IP that is already blocked means the refund route is gone at the moment you open the ticket. That is not a hypothetical edge case; it is written into the policy.

The IP replacement rules make this worse. You get one free replacement within 24 hours of activation, then €8 per swap, limited to once a month, IPv4 only. Exception 7 says a requested IP replacement disqualifies you from a refund. Whether the free first replacement counts as "requested an IP replacement" is not stated anywhere in the public documents.

So you have a 24-hour free swap window sitting on top of a clause that may cancel your refund if you use it. Test first, then ask. Open a ticket that says the IP appears blocked and ask two direct questions: whether the refund is still available on this instance, and whether the free replacement would change that. Keep the answer. It is the only reliable way to resolve the ambiguity, and it costs you nothing but a few hours.

The same caution applies to routing. Third-party reports have noted Singapore Performance's China Unicom return path shifting from CN2 to AS9929 at one point in 2026, and weaker evening performance on Osaka Edge in the Telecom and Mobile directions. Those are single samples and not systematic measurements, so verify the path yourself during 19:00 to 23:00 before you conclude anything. A looking glass result showing AS4809 indicates CN2, AS9929 indicates Unicom premium, and AS58807 indicates CMIN2. A path showing only AS4134, AS4837 or AS9808 is ordinary backbone.

## The right order of operations inside the window

1. Deploy the instance.
2. In the first hour, check the IP against Spamhaus and blocklist.de, and test reachability from the network you actually care about.
3. Run throughput and latency checks in small doses. Stay well under 10 GB total.
4. Repeat the peak-hour test once, between 19:00 and 23:00.
5. Decide whether the line meets your requirement before day 14.
6. If the IP looks bad, ask support about refund eligibility before requesting the free swap.
7. Only after you have decided to keep the service should you configure BGP, IX, or a transfer to another account.

Two timing traps sit outside this sequence. Renewal invoices never qualify, so the decision has to happen before the first renewal date, not after. Flash sale and discounted purchases are final sale from the moment you pay, which makes a Black Friday impulse buy the worst possible way to try a provider whose main selling point is an exit window.

## Renewal prices don't jump, so you may need the refund less than you think

The official pricing page states plainly that what you see is what renewal costs, and that VPS products bill monthly. There is no first-year discount that resets to a higher rate. A €6.95 Cloud plan renews at €6.95, and a €15.95 Frankfurt Performance plan renews at €15.95.

That changes the calculation. A large part of why people care about refund policies is fear of being locked into an introductory price that doubles. Here the risk is concentrated in the first two weeks of fit, not in year two of billing. If the routing or the CPU cap does not suit you, the 14-day window is the moment to act, and after that the cost of staying is stable and predictable.

👉 [Check current Cloud KVM pricing from €6.95/month](https://vps.hosting/?affid=2751)

## Which payment method keeps the refund alive

Card and PayPal are the two that preserve your options. Bank transfer and cryptocurrency are excluded outright, which means paying by either one converts a 14-day trial into a final sale regardless of how the server performs.

V.PS also supports local methods in some countries, including Alipay, iDEAL, Sofort, Bancontact, EPS, Giropay, Multibanco, and Przelewy24. The public documents do not carve these out as non-refundable the way they do crypto and bank transfer, but if you are ordering specifically to test and possibly exit, card or PayPal removes the question entirely.

👉 [Order by card or PayPal and keep the 14-day option open](https://vps.hosting/?affid=2751)

## Limits that decide whether V.PS fits at all

Only Performance carries a contractual commitment to China-optimised routing, and it applies to IPv4 only. Edge commits not to change upstream providers without notice but does not promise China optimisation. Cloud, Storage, Mini and Nano carry no optimisation commitment, and Cloud and Mini in Tokyo run on a separate SoftBank network from Performance, with their own looking glass. Tokyo Performance results tell you nothing about Tokyo Cloud or Mini.

CPU is capped on an hourly average, roughly 20% to 40% of one core depending on line and plan size. Compilation, transcoding and long-running AI agent workloads will hit that ceiling. Disk I/O sustained above 100 MiB/s for four hours triggers a warning and can lead to suspension, and the terms keep the periodic fee payable while a service is restricted.

Backups are not included by default and V.PS disclaims liability for data loss. Performance includes two backup slots and Edge includes one; everything else has none unless you pay for it. Outbound port 25 is blocked by default, and spam-related blacklisting carries a €50 administrative fee plus €50 per hour. Signup requires your real legal name and residential address, checked by an anti-fraud system and by staff; inaccurate details get the order rejected and refunded.

The SLA is 99.9% uptime with 48 hours' notice for planned maintenance, and no compensation amount is published. There is also no datacenter migration: moving to another city means buying a new instance, migrating data yourself, and cancelling the old one.

## Who should buy which line

Performance in Frankfurt at €15.95/month is the cheapest way to get the contractually committed China route, and the obvious pick if mainland latency is the requirement. Tokyo and Singapore Performance at €59.95/month only make sense when the Asian location itself is the point. Cloud at €6.95/month is the right default for a European or multi-region deployment where you are not chasing China optimisation. Storage in Amsterdam suits file and backup workloads. Nano and Mini are annual-only and best treated as fixed-cost monitoring boxes, not as plans you intend to resize.

Skip V.PS if you plan to pay by crypto or bank transfer and still expect a refund, if you need sustained CPU on a €6.95 plan, or if you want guaranteed mainland performance at the lowest tier. In those cases the refund policy will not save you, and the cheap plan will not deliver what you are measuring it against.

## FAQ

**How many times can I get a refund?** Once per account, for the lifetime of the account. Exception 1 is explicit about this.

**Can I refund a renewal invoice?** No. The 14-day policy applies to new orders. Renewals are excluded.

**I used 9 GB of traffic. Can I still refund?** On the traffic criterion, yes, since the threshold is more than 10 GB. The other ten exclusions still apply, so a blocked IP or a crypto payment would still disqualify you.

**My IP is blocked by the GFW. What should I do?** Assume the refund is at risk, because blocking at the time of the request is a listed exclusion. Open a ticket before requesting a replacement and get a written answer on both the refund and whether the free swap affects it.

**Which payment method preserves the refund?** Card or PayPal. Cryptocurrency and bank transfer are non-refundable by policy.

**How long does the money take?** Up to 30 days after V.PS receives the withdrawal notice.

**Is it a full refund?** No. It is the amount paid minus a charge for the days used.

**Does cancelling the service refund me?** No. Cancelling stops the renewal; the refund has to be requested separately.
