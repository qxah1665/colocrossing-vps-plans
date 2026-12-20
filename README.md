# ColoCrossing VPS review: is $3.95/month real, which plan do you need, and can you get a refund?

$3.95 a month buys 1 vCPU, 1 GB RAM, 25 GB SSD and 20 TB of transfer on a 1 Gbps port, and ColoCrossing bills that rate from the first invoice: the store shows no introductory discount and no setup fee. The part worth reading before you pay is the paperwork. There is no money-back window, the written 100% uptime credit is drawn up for colocation customers rather than VPS buyers, and the two largest plans were showing zero stock when the store was last checked. What follows is all six plans, the twelve-month cost of each, and the contract clauses that decide what you can actually claim if something breaks.

> **Quick pick.** A single small site, a proxy or a bot → Starter at $3.95. Two or three containers, a small database or a low-traffic WordPress install → Standard at $6.95. Windows trial images, a Dublin node and 20 TB of monthly traffic on every tier are the reasons to pick ColoCrossing. A refund guarantee, a managed server or a current-generation CPU are the reasons to walk away. 👉 [check the current Starter plan price and what's in stock](https://cloud.colocrossing.com/aff.php?aff=2350)

## All six Cloud VPS plans

Prices below are the flat monthly rates as verified across third-party checks between September and December 2026, and they match the six-tier table ColoCrossing publishes. Every plan includes one IPv4, a 1 Gbps port, 20 TB of transfer, free setup and root access on KVM.

| Plan | vCPU / RAM / SSD | Traffic & port | Price | Order |
| --- | --- | --- | --- | --- |
| Starter | 1 vCPU / 1 GB / 25 GB SSD | 20 TB, 1 Gbps | $3.95/mo | [ order Starter](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Standard | 2 vCPU / 2 GB / 50 GB SSD | 20 TB, 1 Gbps | $6.95/mo | [ order Standard](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Premium | 3 vCPU / 4 GB / 100 GB SSD | 20 TB, 1 Gbps | $13.95/mo | [ order Premium](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Professional | 4 vCPU / 8 GB / 165 GB SSD | 20 TB, 1 Gbps | $24.95/mo | [ order Professional](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise | 6 vCPU / 12 GB / 200 GB SSD | 20 TB, 1 Gbps | $39.00/mo | [ check Enterprise stock](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise+ | 8 vCPU / 16 GB / 330 GB SSD | 20 TB, 1 Gbps | $45.00/mo | [ check Enterprise+ stock](https://cloud.colocrossing.com/aff.php?aff=2350) |

Enterprise and Enterprise+ were showing "0 Available" at check time, with orders described as suspended until more stock arrives. If you need more than 8 GB of RAM, plan on contacting sales instead of self-checkout. Billing can run monthly, quarterly, semi-annual or annual. There is no hourly option at any tier.

## What the $3.95 tier actually gives you

The virtualization is KVM managed through Virtualizor, with full root and the ability to change resource allocations before and after purchase. Image choices cover AlmaLinux, CentOS, Debian, Ubuntu, Fedora, Rocky Linux, SUSE and Windows, plus user-uploaded ISOs, which matters if you run something the panel doesn't ship by default.

Three omissions are worth knowing about. Storage is SSD only, with no NVMe anywhere in the lineup. The plan pages list a single IPv4 and say nothing about IPv6, so confirm that with sales if your stack needs it. And there is no hosting panel included, meaning no cPanel or equivalent: you install and maintain the web stack yourself. One aggregator lists cPanel as a feature, but the more detailed and more recent review found no panel on the base plans, so treat a self-managed stack as the default assumption.

The 20 TB allowance on a 1 Gbps port is the number that separates this from most budget hosts, which cap you at 1–3 TB. Sustained, it works out to roughly 66 GB a day. For a static site, a VPN endpoint, a backup target or a media-heavy project that isn't serving video to thousands of people at once, you will not come close to it.

## Twelve months at ColoCrossing: the real numbers

Because there is no promotional first-term price, the annual math is simple multiplication. Starter runs $47.40 for twelve months, Standard $83.40, Premium $167.40, Professional $299.40, Enterprise $468 and Enterprise+ $540. Whatever you pay in month one is what you pay in month thirteen.

That also changes how a short test works. Take Standard for a week to see whether latency from your users is acceptable, and you still pay $6.95, because billing is per month and there is no hourly meter. Paying monthly until a server has proven itself costs nothing extra here, since the annual cycle is just twelve monthly payments added up.

The store also advertises a separate set of annual plans that sit outside the six-tier monthly lineup, with a 2 GB annual option listed at $19.99/yr in one check. Those are a different product family with their own configuration, so read the annual order page on its own terms rather than folding it into the table above. In per-gigabyte terms the monthly lineup bottoms out at Professional ($3.12 per GB of RAM) and Enterprise+ ($2.81), though the latter is the one that's out of stock.

## Three things the sales page doesn't repeat

The marketing pages say "100% uptime SLA" and "100% network uptime SLA" for VPS, dedicated servers and colocation. The written documents are narrower, and they don't agree with each other.

The master services agreement on the customer portal promises 100% uninterrupted transit to the internet "to all colocation Customers." For each hour, or part of an hour, of downtime in a month, the credit is one day of prorated fees, capped at 50% of that month's charges. Scheduled maintenance of up to 20 minutes a month is excluded, along with anything outside ColoCrossing's direct control. An older terms of service document still linked on the site goes further in the other direction and states that ColoCrossing "makes no guarantees of service of any kind," with no credit schedule at all.

The second issue is who you are signing with. The portal's MSA is issued by HostPapa, Inc., doing business as ColoCrossing, under Ontario law. The older terms describe ColoCrossing as a division of Velocity Servers Inc. The site footer carries a Managed.com logo marked "Deluxe company" without explaining the relationship. Which entity appears on your contract depends on the document shown at checkout, and that document also decides which SLA applies to your VPS. Ask sales, in writing, which agreement and which credit schedule cover a Cloud VPS order before you pay. 👉 [compare the six Cloud VPS plans in the store](https://cloud.colocrossing.com/aff.php?aff=2350)

## Payment, refunds and cancellation

There is no money-back guarantee on any product page, and no free trial. The cloud knowledge base states plainly that ColoCrossing does not offer refunds for Cloud VPS services, covering monthly and annual cycles, partial months and unused time. The older terms say unused fees "may be returned" pro rata after cancellation, which is a possibility rather than a commitment. Assume the first payment is gone.

Under section 4.5 of the master services agreement, a 3.5% service charge applies to invoices paid by card or PayPal, alongside ACH, wire and check. That clause governs MSA customers signing a sales order, and nothing in the documents confirms whether the self-service cloud store applies it to VPS invoices. Check your first invoice, or ask support, before you assume the $3.95 is the final number.

Cancellation goes through the online billing center. A request that arrives less than six days before the invoice due date takes effect from the following billing date, so that invoice still gets charged. Contract customers under the MSA renew automatically and need 60 days of written notice before the end of the term. 👉 [open an account and take the Standard plan for a single month](https://cloud.colocrossing.com/aff.php?aff=2350)

## Windows, backups and the add-ons that change the math

Windows Server 2016, 2019, 2022 and 2025 are selectable on every Cloud VPS plan at no extra charge, but they are trial images. ColoCrossing does not sell Windows licences, so continued use requires a licence you supply. A $3.95 or $6.95 server running Windows legally means adding the cost of that licence, which is easy to miss when comparing against a host that bundles it.

Backups and snapshots are paid add-ons, with backups starting around $2/mo, and the default position is unmanaged: unless you buy managed backup, data recovery is your responsibility. DDoS mitigation appears as a paid add-on on the product pages, while the homepage FAQ says most data center plans include DDoS protection without specifying whether that covers VPS customers. Get it in writing if filtering is the reason you're choosing a host.

Support runs 24/7 by phone at 800-518-9716, through the customer portal and a sales form. There is no support email address published, and the "Chat with Sales" link pointed at an empty placeholder when checked. The older terms state that support is billable at $125.00 per hour in fifteen-minute increments and that every request is eligible, without saying which routine tickets get billed in practice. Ask before opening anything beyond a basic ticket. 👉 [choose a plan and pick the Windows trial image during setup](https://cloud.colocrossing.com/aff.php?aff=2350)

## Six VPS cities, one of them in Europe

Cloud VPS deploys in Buffalo, Los Angeles, Chicago, Dallas, Toronto and Dublin. Dublin is the only European node, which makes this a short list if you need EU latency or an EU presence. The wider facilities page lists ten sites including Atlanta, New York City, San Jose and Seattle, but those belong to the colocation and dedicated side, and two of the names are geographically loose: "New York City" has a Piscataway, New Jersey address and "San Jose" is in Santa Clara.

## Who should buy, and who shouldn't

Buy it if you administer your own server, want 20 TB of transfer without paying per gigabyte, need a Canadian or Irish node, or want a cheap Windows box where you already own the licence. Buffalo and Toronto in particular are unusual options at this price.

Skip it if any of these apply: you want a refund window to test with, you want the host to manage the stack, you want the newest CPU generation (the dedicated lineup starts on Xeon E3 v3 and v6 parts, with Ryzen 7950X and 9950X machines further up), or you need clean, single-entity paperwork for procurement.

## How it compares on price

All figures below are verified as of late 2026 and are listed for reference only.

| Provider | Entry VPS | Notable | Trustpilot |
| --- | --- | --- | --- |
| ColoCrossing | $3.95/mo, 1 GB, 20 TB | 6 cities incl. Dublin; Windows trial | 2.6 (112 reviews) |
| RackNerd | $1.83/mo billed annually, KVM | Many more locations; dedicated from $139 | 4.3 (384) |
| Database Mart | $2.52/mo | US locations; dedicated from $27 | 4.4 |
| InterServer | $3.00/mo, 2 GB | 3 locations | 4.2 (2,532) |
| BuyVM | $3.00/mo, Ryzen, 512 MB | 4 locations | 3.8 (954) |
| HostSailor | $1.95/mo, 512 MB | 3 locations | 4.0 (122) |
| Bacloud | $3.71/mo, 1 GB OpenVZ | 4 locations | 2.9 (31) |
| ServerHub | $5 per 30 days | Xeon dedicated from $48, IPMI, PayPal | — |

RackNerd undercuts the entry price if you pay annually and has far more locations, and Database Mart and InterServer both carry much stronger review scores. ColoCrossing's counterarguments are the 20 TB allowance on the cheapest tier and the Dublin node, neither of which those three match at this price.

On reputation, Trustpilot shows 2.6 out of 5 from 112 reviews. Ranking positions from review aggregators swing so widely for this provider, from the top fifty to near the bottom of lists of a few hundred, that they say more about each site's methodology than about the servers. The recurring complaints in published reviews are consistent with the documents: no refund window, paid backups and DDoS filtering, mismatched legal entities, and dead Terms and AUP links on the live site, which means you cannot read the usage rules before signing up.

## FAQ

**Is there a free trial or refund?** No. No trial, no money-back period, no hourly billing. Your cheapest real test is one month on Starter at $3.95.

**Will my renewal price go up?** There is no introductory pricing to expire, so the monthly rate is the rate. Just confirm the 3.5% card surcharge question and any annual plan you choose separately.

**Can I get IPv6?** Not listed on any plan page. Ask before ordering if you need it.

**Is cPanel included?** No. You get root on a bare KVM instance and build the stack yourself.

**Can I run Windows?** Yes, as a trial image on any plan, with your own licence for continued use.

**Which plan for a single WordPress site?** Starter handles a low-traffic site with a cache in front of it. Move to Standard when you add WooCommerce, a staging copy or more than a couple of containers.

## Before you order

Pick by workload, not by the per-gigabyte table. One small site, a proxy or a tunnel endpoint → Starter at $3.95. Multiple services, a database or 2 GB of headroom → Standard at $6.95, or Premium at $13.95 if you're running several containers. An 8 GB application → Professional at $24.95, and ask sales about Enterprise restocking only if you genuinely need 12 GB.

Two things to confirm before the card comes out. First, which agreement and which SLA appear at checkout, since the marketing page, the MSA and the old terms tell three different stories. Second, whether the first invoice includes the 3.5% card or PayPal surcharge on top of the plan price. Get both answers in writing and the $3.95 tier is a genuinely good deal for an unmanaged box with 20 TB behind it. 👉 [check today's ColoCrossing VPS pricing before you order](https://cloud.colocrossing.com/aff.php?aff=2350)
