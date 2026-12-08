---
permalink: /
title: "About"
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

I study how emerging technologies and platform design change what people buy, create, and pay attention to. I am drawn to new technologies because they often develop faster than our understanding of their economic and societal consequences. My research asks how new forms of digital ownership reshape established markets, how platform design redistributes scarce user attention, and how digital technologies change the flow of information and revenue across platform markets.

<div class="selected-research">
<h2>Research</h2>
{% assign papers = site.publications | sort: "order" %}{% for post in papers %}{% if post.selected %}{% include my-archive-single.html compact=true %}{% endif %}{% endfor %}
<p class="more-link"><a href="/research/">All research &rarr;</a></p>
</div>

