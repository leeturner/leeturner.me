---
title: "My static site wasn't as secure as I thought"
subTitle: Taking a Hugo site on GitHub Pages and Cloudflare from a D- to an A+ on Mozilla Observatory
description: Why a static site isn't automatically secure, and how I added security headers in Cloudflare and SRI in Hugo to go from 25/100 to 115/100 on Mozilla Observatory
date: 2026-12-25T09:00:00Z
slug: static-site-security
layout: post
author: Lee Turner
showtoc: true
comments: true
tags:
  - appsec
  - security
  - hugo
  - cloudflare
  - static-site
---

This December has felt a bit like the 12 days of data breaches. In the space of a fortnight, [Premier Inn](https://retailtechinnovationhub.com/home/2026/12/11/customer-details-exposed-as-uk-hotel-chain-premier-inn-is-hit-by-online-security-incident) and [Travelodge](https://lbc.co.uk/article/travelodge-cyber-attack-latest-data-breach-5HjdpMt_2) both warned guests that someone had got into their booking systems. [Ryanair, Jet2 and Virgin Atlantic](https://www.flightglobal.com/airlines/2026/12/cyberattacks-hit-five-european-airlines-raising-aviation-cybersecurity-concerns/) confirmed that around 575,000 passengers' details were taken through their payments provider, with Wizz Air and LOT disclosing separate incidents in the same week. The [US Justice Department](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/) confirmed a breach as part of a wave of attacks on government servers, and closer to home the ICO [reprimanded HMRC](https://www.lbc.co.uk/article/hmrc-hack-8m-data-slammed-ico-tax-5HjdpmZ_2/) after hackers stole the details of 8.5 million people through a flaw that was left unfixed for nearly six years.

I assume none of those are static sites, but it did get me thinking about my own corner of the internet and whether my house was in order.

For a long time I assumed (probably a little smugly) this site was pretty secure by default. It is a static Hugo site: no database, no admin login, no plugins to keep patched. Compared to running something like WordPress, there just isn't much of an attack surface to worry about, right?

Turns out I was a bit too relaxed about that. I ran a [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory) security scan against the site and it quickly showed that while there is no backend to exploit, there was still plenty of work to do on HTTP security headers and third-party scripts.

## The starting point: D- (25/100)

The first scan came back with a disappointing **D-**, scoring **25/100** and passing **7 out of 12** tests.

![Mozilla Observatory scan summary before the changes: D-, 25/100, 7 of 12 tests passed](/img/blog/2026-12-25-static-site-security/before-summary.png)

![Mozilla Observatory scoring breakdown before the changes](/img/blog/2026-12-25-static-site-security/before-scoring.png)

The main places I was losing points were:

- No Content Security Policy (`Content-Security-Policy`)
- No HSTS (`Strict-Transport-Security`)
- No `X-Frame-Options`
- No Subresource Integrity (SRI) on third-party scripts
- No `X-Content-Type-Options`

These tell the browser what it is allowed to load, stop the site being embedded in someone else's iframe, enforce HTTPS, and make sure a third-party script hasn't been tampered with before the browser runs it.

## Where to put the headers

This site is built with Hugo and hosted on GitHub Pages, and GitHub Pages doesn't let you set custom HTTP response headers.

Fortunately, I already use Cloudflare for HTTPS and proxying the site, which meant I could add all the response headers at the edge in Cloudflare without changing how the site is hosted. The only thing that needed a change in the Hugo repo itself was Subresource Integrity for third-party scripts.

## What I changed

### 1. Cloudflare SSL/TLS Edge Certificates

First up were the built-in TLS and HSTS settings under **SSL/TLS -> Edge Certificates** in Cloudflare:

- **Always Use HTTPS**: turned on
- **HSTS**: enabled, with a max age of 12 months (`max-age=31536000`), **Include subdomains** left off, and **Preload** left off
- **No-Sniff Header** (`X-Content-Type-Options: nosniff`): turned on

One thing to keep in mind with HSTS: Cloudflare warns you before turning it on for a reason. Once a browser sees the HSTS header, it remembers to only talk to your site over HTTPS for the full max age. If your HTTPS setup ever breaks, visitors won't be able to click through to plain HTTP until that timer runs out. Make sure your HTTPS is set up correctly before switching it on, and start carefully if you are unsure.

### 2. Cloudflare Response Header Transform Rule

Next, I added a Response Header Transform Rule in Cloudflare called **"Security headers"** to set the rest of the headers on responses:

- **`Content-Security-Policy`**:

```text
default-src 'none'; script-src 'self' 'sha256-FOgugxy4t2AlKEMK9lNP8b9i4DOjdzse7GtfQh28tPI=' https://gc.zgo.at https://giscus.app https://platform.twitter.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://giscus.app https://platform.twitter.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; media-src 'self'; connect-src 'self' https://leeturner.goatcounter.com; frame-src https://giscus.app https://www.youtube.com https://www.youtube-nocookie.com https://platform.twitter.com https://syndication.twitter.com; manifest-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; object-src 'none'; upgrade-insecure-requests
```

- **`X-Frame-Options`**: `DENY`
- **`Referrer-Policy`**: `strict-origin-when-cross-origin`
- **`Permissions-Policy`**: locked down with `camera=(), microphone=(), geolocation=(), payment=(), usb=()`

The CSP was the part that needed the most thought. Rather than leaving it wide open, I scoped it down to what the site actually uses:

- My own JavaScript, plus a hash for the inline dark-mode script
- GoatCounter for analytics
- giscus for comments
- Twitter embeds
- Google Fonts
- HTTPS images
- My own self-hosted videos
- Frames only for YouTube, giscus, and Twitter
- `frame-ancestors 'none'` so the site can't be framed elsewhere

### 3. Subresource Integrity in the repo ([PR #25](https://github.com/leeturner/leeturner.me/pull/25))

The last piece was in the site's own code. I added Subresource Integrity to the GoatCounter script (`https://gc.zgo.at/count.v5.js`):

```html
<script
  data-goatcounter="https://leeturner.goatcounter.com/count"
  async
  src="https://gc.zgo.at/count.v5.js"
  integrity="sha384-atnOLvQb9t+jTSipvd75X2yginT4PjVbqDdlJAmxMm+wYElFmeR6EmLP5bYeoRVQ"
  crossorigin="anonymous">
</script>
```

The trade-off here is that pinning a script with an SRI hash means you are pinning to that exact version of the file and giving up automatic updates. If the upstream script changes, the browser will refuse to execute it because the hash won't match anymore. For a versioned URL like `count.v5.js` that is a trade-off I am happy with, as long as I remember it is pinned.

That is also why I changed which script the site loads. It used to pull in `count.js`, which is unversioned: GoatCounter can update that file at any time, and the moment they do, the hash no longer matches and analytics stop working. So as part of the same change, I switched to `count.v5.js`, which is fixed to version 5 and won't change underneath me.

## What I messed up in the process

Of course, the first version of the CSP wasn't quite right. Once I turned it on and clicked around the site, I found it was blocking self-hosted videos in the microblog, including [this post](https://leeturner.me/microblog/2026-11-17t21-13/).

The fix was simple once I spotted it: adding `media-src 'self'` to the CSP.

I should have been more careful figuring out what actually runs on my site before writing the CSP.

## The result: A+ (115/100)

The next Mozilla Observatory scan looked a lot healthier: **A+**, **115/100**, passing **12 out of 12** tests.

![Mozilla Observatory scan summary after the changes: A+, 115/100, 12 of 12 tests passed](/img/blog/2026-12-25-static-site-security/after-summary.png)

![Mozilla Observatory scoring breakdown after the changes](/img/blog/2026-12-25-static-site-security/after-scoring.png)

The extra 15 points came from bonus marks on `Referrer-Policy`, Subresource Integrity, and `X-Frame-Options` being covered via CSP (`frame-ancestors`).

Adding headers like this isn't quite "set and forget". As the site changes and grows I'll need to remember to update the CSP as required. I guess this is always the way where security is concerned - the trade-off between security and convenience. The nice thing about keeping the headers in Cloudflare is that if something does break, I can toggle the rule off in a couple of clicks while I fix it.

## What I didn't do

Observatory still left a few suggestions and I decided to leave them for now:

- **Removing `unsafe-inline` from styles**: a handful of inline styles in my theme's templates and the microblog video embeds still rely on it, so tightening that up isn't worth the faff right now.
- **HSTS preload**: getting onto the browser preload list is a much bigger commitment and painful to undo if you ever need to, so I left preload off.
- **COEP / COOP**: I didn't add `Cross-Origin-Embedder-Policy` or `Cross-Origin-Opener-Policy`. They don't cost any points on Observatory, and COEP in particular can break third-party embeds like YouTube and Twitter, so it isn't worth the risk for a site like this.

All in all, I am pretty happy with the result.

## Give it a try

If you run a static site and haven't pointed a security scanning tool at it in a while, it is well worth a few minutes to see what comes back. I was definitely guilty of assuming "static means secure".

If you spot anything I missed or have a better way of handling any of these headers on Hugo and Cloudflare, let me know what you think :)
