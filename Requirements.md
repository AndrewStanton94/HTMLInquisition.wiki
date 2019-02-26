# Page selection
Ways that HI can get the pages to process
* User given list
* Scrape links from a given page
Should support white | black lists

# Data acquisition
Get selected element attributes and store them in a JSON representation
* Select particular elements
* Extract element attributes starting from a root element

Each page will be represented by named collections and items

# Evaluation
## Validate elements
Checking for issues:
* Spacing, identify multiple spaces
* Existence of inline styling
* Formatting of numbers & currency
* Text that needs to be in brackets (could limit to particular locations)
* Check the maths works (E.g. credits examples)

## Compare elements
Pages elements should be compared against:
* Other items on the page
* Items on other pages
* Against other data sources
    * CSV
    * List of valid items

The comparison options:
* String matching (E.g.Consistent commas and brackets)
* String contains
* RegExp matching

## Compare page layout
The objective is to ensure that all pages have the same layout

This could be validated by:
* **Specification**

    Use notation to describe what should be on the page.

    Considering CommonMark based syntax but expressing the requirements might be counter to the ideology of Markdown.
* **Other pages**
    Generate a corpus from relevant pages and determine the layout by consensus

## Navigation bar (on page navigation)
* Check order of items in the list
* Check there is a target item on the page

# Consensus
Find different versions of data items.
Give quantities and where the instances are.

* With hyphens
* Brackets
* Capitalisations

# Change detection
Hash the content and save that with the page representation. Store this and compare with current version of the page.

Would there page page changed metadata? In header?
Date may be on page. Set up a way to capture that.

Detect varieties of components.

# URL tools
* Check the link is valid
* Look for targets and titles