---
layout: post
title: "Taming Unwanted Firefox Messages on Mac OS X"
date: 2026-12-04
author: Doeke Zanstra
category: ICT
---

I use Firefox occasionally on my Mac for some websites where Safari doesn't cut it. Some sites have render problems and/or sluggish JavaScript. Yesterday I came across a blog article [by Vasilis](https://social.vasilis.nl/@vasilis/117724295549606046) on [Taming unwanted Firefox messages](https://vasilis.nl/nerd/2026/taming-unwanted-firefox-messages/). He doesn't mention it, but these instructions are obviously specific to Linux. So I thought of translating these instructions for Firefox users on Mac OS X.

Turns out there is a technical reason why JSON doesn't work. They implemented a system based on [Mac OS X's native _defaults_ system](https://firefox-admin-docs.mozilla.org/guides/policies-configuration/#configuring-firefox-on-macos) instead. There is also [documentation on all policy options](https://firefox-admin-docs.mozilla.org/reference/policies/). My use-case is different from Vasilis', because I use Firefox interactive. So The lines I ran from the terminal are, to stop the nagging (I put remarks for the settings I didn't want):

```bash
set_firefox() {
  sudo defaults write /Library/Preferences/org.mozilla.firefox $1 -bool $2
}
### First enable policies
set_firefox EnterprisePoliciesEnabled TRUE

#set_firefox DisableProfileRefresh TRUE
set_firefox UserMessaging__ExtensionRecommendations FALSE
set_firefox UserMessaging__FeatureRecommendations FALSE
set_firefox UserMessaging__UrlbarInterventions FALSE
set_firefox UserMessaging__SkipOnboarding TRUE
set_firefox UserMessaging__MoreFromMozilla FALSE
set_firefox UserMessaging__FirefoxLabs FALSE
#set_firefox UserMessaging__Locked TRUE
set_firefox IPProtectionAvailable FALSE
#set_firefox DisableAppUpdate TRUE
#set_firefox TranslateEnabled FALSE

### Remove function from environment again
unset -f set_firefox
```


<hr>

<small>Disclaimer: This design is copied from the _NewsFax_-theme of the [NetNewsWire](https://netnewswire.com ) RSS reader. </small>

<link rel="stylesheet" href="/images/news_fax/stylesheet.css">
