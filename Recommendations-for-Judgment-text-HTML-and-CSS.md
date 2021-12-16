This page describes the approach and rationale for the HTML and CSS approach used in the example Judgment text page contained in this repository. The overall approach seeks to be inclusive and make the most of the Web while retaining (so far as is possible) the expected formatting across different contexts of use


## Ensure standards compliant, valid HTML

This will improve resilience, ensure greater consistency across user agents and help meeting the accssibility duty. WCAG Success Criterion 4.1.1 (Level A) states 

> “In content implemented using markup languages, elements have complete start and end tags, elements are nested according to their specifications, elements do not contain duplicate attributes, and any IDs are unique, except where the specifications allow these features. (Level A)”

Test this by running Judgment text pages through the HTML validator

## Structure HTML to support reading order without reliance upon CSS 

The example page provided has used various techniques to ensure judgment HTML is structured to support reading order without reliance upon CSS (which is what will be experienced by many users of assistive technology). We then use CSS to recreate the desired layout. This is important in relation to Success Criterion 1.3.2:

> “The intent of this Success Criterion is to enable a user agent to provide an alternative presentation of content while preserving the reading order needed to understand the meaning”

