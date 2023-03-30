# Hidden Preferences

## Introduction

This document provides information about hidden preferences available in Sage-Like. Hidden preferences are options that are not included in the user interface due to their low significance or technical intricacy.

## How to Access Hidden Preferences

You can access hidden preferences from the Options page Web console.

1. Open the Sage-Like Options page.
2. Open the Web Console by pressing **_Ctrl + Shift + K_** (**_Cmd + Option + K_** on OS X).
3. To list a preference current value, type its name using the pattern: `preferences.[preference_name]` and press Enter.
4. To change a preference value, type its name and the new value using the pattern: `preferences.[preference_name]=[new_preference_value]` and press Enter.

## List of Hidden Preferences

### **<u>Animated Slide Down Panel</u>**

This preference enables or disables the animated sliding down/up transition of the sidebar popup dialogs.

This preference is enabled by default.

**Usage:** To disable the animation, type `preferences.animated_slide_down_panel=false` in the web console. To enable it again, change `false` to `true`.

---
<br>

### **<u>Single Block Mode in Preferences Page</u>**

This preference enables or disables the single block mode in the Options page. When the single block mode is enabled, only a single block of options is displayed at a time (e.g., Feeds, Behavior, Appearance), and navigation is only possible using the bulleted block names on the left. When the mode is not enabled, scrolling is also available, and all blocks are visible.

This preference is disabled by default.

**Usage:** To enable the single block mode, type `preferences.single_block_mode_in_prefs_page=true` in the web console. To disable it again, change `true` to `false`.

---
<br>

### **<u>Strict RSS Content Types</u>**

Sage-like features include the ability to recognize web requests that retrieve RSS feeds and redirect them to a Feed Preview page for display. This recognition is achieved by examining the `content-type` response header.

The response header `content-type` should match the regex pattern `/application/(((rss|rdf|atom)\+xml)|((rss|feed)\+json))/`, which is the strict match pattern for well-configured RSS feeds. However, not all RSS feeds are well-configured, which means that not all feeds can be recognized and displayed in the Feed Preview page.

For debugging and development purposes, there is a more lenient match pattern `/(application|text)/((((rss|rdf|atom)\+)?xml)|(((rss|feed)\+)?json))/`, that will redirect almost all XML/JSON web requests to a Feed Preview page. However, this pattern can result in many false positives, which can be annoying and may produce unexpected results.

This preference is enabled by default.

**Usage:** To disable the strict matching and use the lenient pattern, type `preferences.strict_rss_content_types=false` in the web console. To enable it, replace `false` with `true`.

**WARNING:** The result of setting this preference to `false` is that Sage-Like will treat nearly any XML file as an RSS feed and attempt to display it with Feed Preview.

---
<br>
