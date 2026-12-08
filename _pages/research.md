---
title: "Research"
permalink: /research/
---

{% include base_path %}

I study how new digital technologies and platform design change market outcomes and the behavior of firms, creators, and consumers. See also my [talks](/talks/) and the [research agenda](#research-agenda) below.

{% assign papers = site.publications | sort: "order" %}

<h2>Publications</h2>
{% for post in papers %}{% if post.published == "yes" %}{% include my-archive-single.html %}{% endif %}{% endfor %}

<h2>Working Papers</h2>
{% for post in papers %}{% if post.published == "no" %}{% include my-archive-single.html %}{% endif %}{% endfor %}

<h2 id="research-agenda">Research agenda</h2>

I work with large-scale platform, blockchain, and web data, often building these datasets myself around changes in platform rules, technologies, or market conditions that support causal identification. My work is organized around three streams.

**Market boundaries and the value of digital ownership.** How do new forms of digital ownership reshape established markets? I study when digital and physical goods act as substitutes or complements, and how the value of digital ownership depends on the economic rights attached to it, such as licensing and resale royalties.

**Platform design and scarce attention.** Platforms, creators, and firms compete for users' attention. I study how platform design choices, such as lowering creation costs or nudging users to keep conversations going, change who receives attention and with what consequences.

**Information and revenue flows in digital markets.** I study how digital technologies change the flow of information and revenue across platform markets, such as how VPN use affects pricing in geographically segmented markets and what that means for digital creators.
