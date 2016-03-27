Please scribble on this page. Answer unanswered questions. Pose more. Go nuts.

# Initial Goal
Extract the textual content of a web page.

More specifically, extract the "main attraction" content: the content the user went there to read. Equivalently, extract the content the URL stably refers to, not ads or nav or noise that change dynamically.

Our proximal use case is to provide input to a full-text indexer, likely client-side, to augment Awesome Bar results.

# Other Possible Uses
* Provide lighter page downloads for people with lower bandwidth or battery.
* Enable meeting accessibility needs in clever new ways.
* Feed into (or be) a categorizer of web pages so we could, for example, cluster ActivityStream entries.

# Prior art
* [Readability](Readability) (used in Safari, FF Reader View). This is a very good start but has high standards for getting the answer "right", giving up altogether when it lacks confidence. For Awesome Bar purposes, it's more important to index something (even if it's every textual thing on the page) rather than nothing. Err on the side of extracting too much.
* OmniWeb's full-text indexing of visited pages
* [Chrome's distraction-free-browsing mode](http://the-digital-reader.com/2015/02/25/google-launches-distraction-free-reading-mode-for-chrome/) ([discussion](ChromeDistractionFreeBrowsing))
* [Diffbot](https://en.wikipedia.org/wiki/Diffbot), a startup that extracts semantic data from web pages using visual cues
* [FTS plans for Places circa Firefox 3 & 4](https://wiki.mozilla.org/Places:Full_Text_Indexing)
* [Methods for Web Content Analysis and Context Detection](https://github.com/Cap7pdx/phoenix-node) - research paper from PSU Capstone program
* [Embedly](http://embed.ly/) is a service that pulls out things like dominant colors, content, and keywords from pages. We're using it in ActivityStream.

# Indicators
Things we can look at to identify The Content or other metadata:
* A div tag with p tags in it (Readability)
* HTML density
* Regions that are visually largest on the page (unprecedented)
* Regions with id≈"content"
* Link density
* Repeatedness of phrases (expensive) (unprecedented)
* Stability over time (vs. changing ads etc.)
* [oEmbed](http://oembed.com/) embeds
* Microformats (which Firefox has a full parser for already)
* Open Graph data

# Extract
* Content
* Whether a page appears to be one thing (an article) or a list of things (an index, etc.)
* Dominant colors
* Icons (beyond favicon?)
* Page category (recipe, comic, article, photo, video). What if Firefox had a recipe box, for instance? You could search for recipes which used certain ingredients (that you had)—or didn't (vegetarian). Really opens up the potential for semantic querying.
* Any Next and Previous button (so we can standardize navigation)

# People to talk to
* Olivier over in Content Services, Rebecca Weis, and Chuck Harmston worked on automatic page categorization.

# Crazy ideas
* Crowdsource-train the thing.