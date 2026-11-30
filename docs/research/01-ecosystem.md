# Module 1: The ecosystem

**Goal:** know who the parties in online advertising are, what each one wants, and where Meowtize fits among them. Every later module builds on this map.

**Status:** in review. See the [checkpoint](#checkpoint) at the end.

---

## 1. The three parties who matter

Strip away the technology and online advertising has three parties:

| Party | What they have | What they want |
|---|---|---|
| **Advertiser** | Money and something to promote | Attention from the right people, at a price that pays off |
| **Publisher** | A site or app with an audience | Revenue from that audience without driving it away |
| **User** | Attention | The content. Ads are tolerated at best, so they must not be intrusive. |

Google's own description of AdSense says the same thing in one line: "The ads are created and paid for by advertisers who want to promote their products" and AdSense "provides a way for publishers to earn money from their online content" ([AdSense: how it works][adsense-how]).

Everything else in the industry is **machinery between advertisers and publishers**: it decides which ad shows where, measures what happened, and moves the money.

## 2. The machinery in between

| Piece | Works for | What it does |
|---|---|---|
| **Publisher ad server** | Publisher | Holds the publisher's inventory (ad units) and campaigns, and picks the ad for each request. Example: Google Ad Manager, which lets publishers "decide where to show ads… how much those ads cost advertisers, and report on ad campaign activity" ([Ad Manager overview][gam-what]). |
| **Ad network** | Both sides | Gathers many advertisers and many publishers, and matches them. AdSense is one: Google calls it "our easy-to-use ad network… connecting publishers with advertisers around the world" ([Google blog, 2023][blog-rs]). |
| **Ad exchange** | Both sides | A marketplace that runs an **auction per impression** among many buyers. OpenRTB defines it as "a service that conducts an auction among bidders per impression" ([OpenRTB 2.6 §1.5][ortb]). |
| **SSP** (sell-side platform) | Publisher | Sells a publisher's inventory into exchanges and to buyers, trying to get the highest price. OpenRTB lists SSPs among the "suppliers of publisher inventory" ([OpenRTB 2.6 §1.1][ortb]). |
| **DSP** (demand-side platform) | Advertiser | Buys impressions for advertisers, bidding automatically. In OpenRTB terms it is a **bidder**: "an entity that competes in real-time auctions to acquire impressions", acting for a **seat** such as an advertiser or agency ([OpenRTB 2.6 §1.5][ortb]). |
| **Header bidding wrapper** | Publisher | Code on the page that asks several demand partners for bids *before* calling the ad server, so their bids compete with the ad server's own ads. Prebid is the main open-source one ([Prebid: intro to header bidding][prebid-hb]). |

Most real publishers use several of these at once. Google notes that publishers today "use a combination of direct sales, ad networks and sell-side platforms to sell their ad space, often using multiple technologies simultaneously" ([Google blog, 2023][blog-rs]).

## 3. How it fits together

A simplified view of a large publisher's setup. Ads and requests flow along the arrows; money flows the opposite way.

```mermaid
flowchart LR
    U[User's browser] -->|ad request| PAS[Publisher ad server]
    HB[Header bidding wrapper] -->|bids gathered first| PAS
    HB --> SSP
    PAS -->|unsold impressions| SSP[SSP / ad exchange]
    SSP -->|bid request| DSP1[DSP A]
    SSP -->|bid request| DSP2[DSP B]
    DSP1 -.->|acts for| ADV1[Advertiser seats]
    DSP2 -.->|acts for| ADV2[Advertiser seats]
    PAS -->|direct campaigns| DIRECT[Direct-sold and house ads]
```

The ad server makes the final decision. Prebid describes the common setup: bids are gathered first, then "the ad server considers all available ads that could be displayed, including the header bid(s)" and "displays the winner for each ad unit" ([Prebid][prebid-hb]).

### Why so many layers?

Each layer was added to fix a problem the previous setup had:

1. **Direct deals:** the publisher sells space to an advertiser by contract. Good prices, but it only works for big publishers with sales teams.
2. **Ad networks** let small publishers sell to many advertisers without a sales team. AdSense, launched about twenty years before its 2023 update ([Google blog][blog-rs]), is this layer.
3. **Exchanges and real-time bidding (RTB)** let buyers bid per impression, "while a consumer is waiting" ([OpenRTB §1.5][ortb]), instead of buying blocks of impressions in advance.
4. **Header bidding** gave publishers back control. Before it, the ad server "starts running through their inventory, picks an ad… Did the publisher get the best price possible?… historically no one actually knew" ([Prebid][prebid-hb]). Header bidding lets outside bids compete directly.

## 4. Where AdSense sits

AdSense is an **ad network for publishers of any size**, with Google's huge advertiser base behind it:

- **Integration:** "You make your ad spaces available by pasting ad code on your site" ([AdSense: how it works][adsense-how]).
- **Selection:** "Advertisers bid to show in your ad spaces in a real-time auction. The highest paying ads show on your site" ([same][adsense-how]).
- **Demand:** "it delivers ads served by Google Ads to your site" ([same][adsense-how]). Google Ads is effectively the DSP for Google's own advertisers. AdSense also accepts third-party buying platforms ([revenue share][adsense-rs]).
- **Billing:** "We handle the process of billing all advertisers and networks" ([same][adsense-how]).

**How the money splits** (since the 2023 update):
- The publisher receives **80%** of revenue *after* the buying platform takes its fee. When the buyer is Google Ads, Google Ads keeps on average **15%**, so overall the publisher keeps **about 68%** ([Google blog][blog-rs], [AdSense revenue share][adsense-rs]).
- AdSense moved "from primarily paying publishers per click to the display industry standard of paying per impression" ([Google blog][blog-rs]). That shift is why impression measurement (Module 5) matters so much.

**AdSense vs. Ad Manager:** Ad Manager is the full **publisher ad server**, for publishers who "manage significant direct sales". It can use AdSense, Ad Exchange and third-party networks as demand sources ([Ad Manager overview][gam-what]).

## 5. A look ahead: how an ad server ranks demand

Ad Manager shows how a publisher ad server ranks different kinds of demand. Each **line item** (a campaign's booking) has a type, and each type has a priority, where "the lower the number, the higher the priority" ([Ad Manager: line item types][gam-li]):

| Line item type | Priority | Guaranteed? | Used for |
|---|---|---|---|
| Sponsorship | 4 | Yes | A buyer "takes over" a page or site for a share of impressions over a period |
| Standard | 6, 8 or 10 | Yes | A fixed number of impressions between two dates; delivery is paced to hit the goal |
| AdSense / Ad Exchange | 12 | No | Letting network and exchange buyers compete |
| Network, Bulk, Price priority | 12 | No | Remnant (unsold) inventory, competing mostly on price |
| **House** | **16** | No | "Advertising your own products and services"; serves only when nothing else is available, as a fallback |

**Why this matters for Meowtize:** every ad Meowtize shows to begin with is, in industry terms, a **house ad**: your own products, in your own apps. Module 4 covers how ranking, weighting and pacing work.

## 6. A look at real-time bidding (OpenRTB)

OpenRTB is the IAB Tech Lab protocol exchanges and bidders use to talk to each other. Even if Meowtize never uses it, seeing it explains how the industry works:

- **Flow:** "Ad requests originate at publisher sites or applications. For each inbound ad request, bid requests are broadcast to bidders, responses are evaluated under prevailing auction rules, and a winner is selected" ([OpenRTB 2.6 §2][ortb]).
- **Transport:** bid requests are HTTP POST. A bidder with no bid answers **HTTP 204** ([§2.1][ortb]).
- **Deadline:** `tmax` is the "maximum time in milliseconds the exchange allows for bids to be received including Internet latency" ([§3.2.1][ortb]). The whole auction happens while the page loads.
- **Auction type:** `at` = **1** for first price (the winner pays their bid) or **2** for "second price plus" (the winner pays just above the second-highest bid). The default is 2 ([§3.2.1][ortb]).

Module 2 traces one request through these steps in detail.

## 7. Trust: who may sell this site's ads?

Many middlemen create room for fraud: someone can claim to sell ad space on a site they don't own. The IAB's **ads.txt** standard is "part of a broader effort to eliminate the ability to profit from counterfeit inventory" ([ads.txt 1.1][adstxt]).

- The publisher puts a plain-text file at `/ads.txt` on its domain. Since only the site owner can do that, it proves "that the website authored the file" ([§3][adstxt]).
- Each line lists an **authorised seller**: `<ad system domain>, <publisher account ID>, <DIRECT|RESELLER>, <certification ID (optional)>`.
  - **DIRECT:** "the Publisher (content owner) directly controls the account".
  - **RESELLER:** "the Publisher has authorized another entity to control the account… and resell their ad space" ([§3.2][adstxt]).
- Version 1.1 (2022) added `OWNERDOMAIN` (who owns the site) and `MANAGERDOMAIN` (an exclusive monetisation partner) ([§3.5.1][adstxt]).

Module 6 covers trust and safety in full.

## 8. Where Meowtize sits

Compared with the map above, Meowtize is **a small publisher ad server with its own network of client apps**:

```mermaid
flowchart LR
    subgraph Meowtize
      AS[Ad server: ad units, ads, selection, tracking]
    end
    A1[Client app: Syntype] -->|ad request| AS
    A2[Future client apps] -->|ad request| AS
    YOU[You, as the advertiser] -->|create ads| AS
```

| Role | In the industry | In Meowtize |
|---|---|---|
| Advertiser | Many companies, through DSPs or networks | **You**, at least at first |
| Publisher | Site or app owners | **You** (Syntype and any other client app) |
| Ad server | Ad Manager, Revive, … | **Meowtize** |
| Ad network | AdSense and others | Meowtize, once it serves several client apps |
| Exchange, SSP, DSP, RTB | The programmatic layer | **Not needed.** No outside buyers. |
| Header bidding | Publisher-side wrapper | **Not needed.** One source of ads. |
| ads.txt | Protects against inventory fraud on exchanges | **Not needed yet.** Nobody resells your inventory. |

**What this means:**
- Meowtize looks like AdSense from the outside (a script tag plus slots in any app), but inside it is closer to a **publisher ad server running house and direct campaigns**, like a small part of Ad Manager.
- Dropping the programmatic layer removes most of the industry's complexity: no auctions under time pressure, no bid requests, no reseller chains.
- **The one question that changes the design** is whether other people will ever advertise through Meowtize. If only you advertise, you don't need billing, budgets or advertiser accounts. If others will, you need those, plus ad review and stronger fraud protection. See the decision point below.

---

## Checkpoint

### 1. Explain it back

Answer in your own words in chat:

1. What do the advertiser, the publisher and the user each want, and where do their interests conflict?
2. What's the difference between an **ad network** and an **ad exchange**? Which one is AdSense?
3. In OpenRTB, what is a **bidder** and what is a **seat**? Which industry component plays the bidder role?
4. Why would a publisher use **header bidding** when they already have an ad server?
5. In Ad Manager, why does a **house** line item have the lowest priority (16)? What does that tell you about the ads Meowtize will show first?

### 2. Hands-on trace: read a real ads.txt

1. Pick a news or blog site that shows Google ads, and open `https://<that-site>/ads.txt` in your browser.
2. Find lines that start with `google.com`. The second field (`pub-…`) is the site's Google publisher account ID; it's the same ID AdSense uses in its `ca-pub-…` tag.
3. For each line, note whether it is **DIRECT** or **RESELLER**. Count how many companies are allowed to sell this site's ads.
4. Look for `OWNERDOMAIN` or `MANAGERDOMAIN` near the top.
5. Write down one thing that surprised you.

### 3. Source check

Every claim above links to its source below. If something reads as wrong or unclear, follow the link.

### 4. Decision point

| # | Item | Rating | Recommendation |
|---|---|---|---|
| 1 | **Real-time bidding / exchange integration** (OpenRTB) | Optional | **Defer.** Only useful with outside buyers. Adds strict latency requirements and a whole protocol. |
| 2 | **Header bidding / outside demand** (e.g. Prebid) | Optional | **Defer.** One source of ads means nothing to compete with. |
| 3 | **ads.txt** for client apps | Optional | **Defer.** Only matters once inventory is sold through programmatic channels. |
| 4 | **Priority tiers** (direct ads above house ads) | Important | **Decide in Module 4**, where ranking is covered. Recorded here so it isn't lost. |
| 5 | **Who advertises?** Only you, or other people too? | Crucial | **Your decision.** It's the biggest design fork: outside advertisers bring advertiser accounts, budgets, billing, ad review and stronger fraud protection. |

---

## Sources

- [adsense-how]: Google AdSense Help, "How AdSense works". https://support.google.com/adsense/answer/6242051
- [adsense-rs]: Google AdSense Help, "AdSense revenue share". https://support.google.com/adsense/answer/180195
- [blog-rs]: Google, "Updates to how publishers monetize with AdSense" (2023). https://blog.google/products/adsense/evolving-how-publishers-monetize-with-adsense/
- [gam-what]: Google Ad Manager Help, "Google Ad Manager overview". https://support.google.com/admanager/answer/6022000
- [gam-li]: Google Ad Manager Help, "Line item types and priorities". https://support.google.com/admanager/answer/177279
- [ortb]: IAB Tech Lab, OpenRTB 2.6. https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md
- [adstxt]: IAB Tech Lab, ads.txt 1.1. https://iabtechlab.com/ads-txt/ (text read from the Tech Lab's GitHub copy: https://github.com/InteractiveAdvertisingBureau/Supply-Chain-Validation)
- [prebid-hb]: Prebid.org, "Introduction to header bidding". https://docs.prebid.org/overview/intro-to-header-bidding.html

[adsense-how]: https://support.google.com/adsense/answer/6242051
[adsense-rs]: https://support.google.com/adsense/answer/180195
[blog-rs]: https://blog.google/products/adsense/evolving-how-publishers-monetize-with-adsense/
[gam-what]: https://support.google.com/admanager/answer/6022000
[gam-li]: https://support.google.com/admanager/answer/177279
[ortb]: https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md
[adstxt]: https://iabtechlab.com/ads-txt/
[prebid-hb]: https://docs.prebid.org/overview/intro-to-header-bidding.html
