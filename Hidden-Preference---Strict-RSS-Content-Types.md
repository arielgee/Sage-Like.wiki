# Hidden Preference - Strict RSS Content Types

Sage-like features include the ability to recognize web requests that retrieve RSS feeds and redirect them to a Feed Preview page for display. This recognition is achieved by examining the `content-type` response header.

The response header `content-type` should match the regex pattern `/application/(((rss|rdf|atom)\+xml)|((rss|feed)\+json))/`, which is the strict match pattern for well-configured RSS feeds. However, not all RSS feeds are well-configured, which means that not all feeds can be recognized and displayed in the Feed Preview page.

For debugging and development purposes, there is a more lenient match pattern `/(application|text)/((((rss|rdf|atom)\+)?xml)|(((rss|feed)\+)?json))/`, that will redirect almost all XML/JSON web requests to a Feed Preview page. However, this pattern can result in many false positives, which can be annoying and may produce unexpected results.

This preference is enabled by default.

**Usage:** To disable the strict matching and use the lenient pattern, type `preferences.strict_rss_content_types=false` in the web console. To enable it, replace `false` with `true`.

**WARNING:** The result of setting this preference to `false` is that Sage-Like will treat nearly any XML file as an RSS feed and attempt to display it with Feed Preview.