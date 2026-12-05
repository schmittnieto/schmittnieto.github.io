---
title: "Azure Local Checklist"
date: 2026-12-05
published: true
excerpt: "Everything an Azure Local project has to settle before and after the deployment, in one list that only shows what applies to your project."
permalink: /azurelocal-checklist/
redirect_from:
  - /azure-local-checklist/
  - /blog/azure-local-checklist/
categories:
  - Blog
tags:
  - Azure Local
  - Planning
  - Tools

sticky: false

# The read time would count the interface text of the embedded checklist
read_time: false

# The post embeds the whole checklist (about 570 KB of HTML and script),
# so the feed carries the excerpt only.
feed:
  excerpt_only: true

# The full banner carries the title as text, so it serves as teaser and
# social image only. The hero uses a crop without the text, otherwise the
# page title would sit on top of the same words.
header:
  teaser: "/assets/img/post/2026-12-05-azure-local-checklist.webp"
  image: "/assets/img/post/2026-12-05-azure-local-checklist-hero.webp"
  og_image: "/assets/img/post/2026-12-05-azure-local-checklist.webp"
  overlay_image: "/assets/img/post/2026-12-05-azure-local-checklist-hero.webp"
  overlay_filter: 0.5
  caption: ""

sidebar:
  nav: "Azurelocal"
---

## Introduction

Welcome to a new article on my blog. This time it comes with a tool.

When an Azure Local go-live slips, the deployment itself is rarely the reason. A VLAN isn't trunked on the switches. The firewall still inspects TLS. The hardware was ordered before anyone measured what runs today, so the cluster is too small by the time the migration starts. None of it is hard. The work sits with different teams and the rules sit on dozens of Microsoft Learn pages, so nobody has the whole list in front of them.

I wanted that list in one place, cut down to the project in front of me. That is the **Azure Local Checklist**. You describe what you're building and it hides everything that doesn't apply: a new hyperconverged cluster with the default choices ends up with just under 300 of its 617 items. Each item tells you who owns it, what it waits for and which page the rule comes from.

It works next to my [Azure Local Calculator](/azurelocal-calculator/). The calculator tells you how big the platform has to be and what it costs. The checklist tells you what has to be ready before anyone starts the deployment.

The checklist is a community tool. It isn't official Microsoft documentation and comes without warranty or support. I checked every item against Microsoft Learn for Azure Local 2611, but Azure Local changes with every release, so read the linked sources before you sign off an item.
{: .notice--info}

## How I Use It

- **Settle the scope first.** The deployment type and the starting point change the list the most. If a decision is still open, turn on **Show items outside the scope** to see the other items dimmed.
- **Work from the top.** The default order follows the dependencies, so the list reads like a project plan. **Ready to start** shows what the teams can pick up today.
- **Send each team its part.** Filter by owner and export a CSV for the network team or a PDF for the steering meeting.
- **Save the project as a file.** Your progress stays in your browser and nothing is uploaded. The **Project** menu saves a JSON copy that you can keep or share with the team.

## The Checklist

{% include azurelocal-checklist.html %}

## Feedback

The source lives in the [AzureLocal-Checklist](https://github.com/schmittnieto/AzureLocal-Checklist) repository on GitHub. If an item is wrong or one is missing, open an issue or a pull request with the Microsoft Learn page behind it. Every item points to its source and new ones should too. I would greatly appreciate your feedback 🤗
