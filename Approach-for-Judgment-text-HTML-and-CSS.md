This page describes the rationale for the HTML and CSS approach used in the example Judgment text page presented in the Flask application. Many of these will be necessary, while some are 'nice to have'. The overall approach seeks to:

* meet the needs across various contexts of use (incl. mobile etc.), 
* comply with the [accessibility duty](https://www.gov.uk/guidance/accessibility-requirements-for-public-sector-websites-and-apps), and;
* make the most of the Web while retaining (so far as is possible) the paper document formatting across different contexts of use.

Each heading below describes key aspects of the approach. In summary, we have:

* [Used standards compliant, valid HTML](#used-standards-compliant-valid-html)
* [Structured HTML to support reading order without reliance upon CSS](#structured-html-to-support-reading-order-without-reliance-upon-css)
* [Changed default font size at different screen widths](#changed-default-font-size-at-different-screen-widths)
* [Modified the layout for smaller screens](#modified-the-layout-for-smaller-screens)
* [Exposed semantic roles, where apprpriate](#exposed-semantic-roles-where-appropriate)
* [Introduced a HTML heading hierarchy that reflects the document structure](#introduced-a-html-heading-hierarchy-that-reflects-document-structure)
* [Included anchor links to provide quick access to and sharing of each paragraph over HTTP](#included-anchor-links-to-provide-quick-access-to-and-sharing-of-each-paragraph-over-http)
* [Used ARIA to hide decorative content from assistive technologies](#used-aria-to-hide-decorative-content-from-assistive-technologies)
* [Externalised CSS and used the BEM methodology](#externalised-css-and-used-the-bem-methodology)
* [Followed performance best practices](#followed-performance-best-practices)
* [Ensured a CSP that is effective against XSS attacks](#ensured-a-csp-that-is-effective-against-xss-attacks)
* [Avoided justified text](#avoided-justified-text)
* [(Not done yet) Image size, format and text alternatives](#not-done-yet-image-size-format-and-text-alternatives)

## Used standards compliant, valid HTML

This will improve resilience, ensure greater consistency across user agents and is **necessary to meet the accessibility duty**. WCAG Success Criterion 4.1.1 (Level A) states 

> “_In content implemented using markup languages, elements have complete start and end tags, elements are nested according to their specifications, elements do not contain duplicate attributes, and any IDs are unique, except where the specifications allow these features. (Level A)_”

**How to test:** run Judgment text pages through a HTML validator (Note: The HTML example in this repository has no errors or warnings)

![Screen shot of judgment page validating](https://raw.githubusercontent.com/nationalarchives/ds-judgments-frontend/main/repo_images/validation.png?token=AD2CJS4EI6PMHV3KF42TOWDBYSF3Y)

## Structured HTML to support reading order without reliance upon CSS 

This is necessary to comply with the accessibility duty.

The judgment text page included in the Flask application is structured to support reading order without reliance upon CSS. This rendering will be experienced by many users of assistive technology, users who choose to enable **reader mode** in their browsers, and the small number of users for whom CSS fails to load. We have then used CSS to recreate the desired layout. This is visible by looking at the source code for the Judgment header. 

Ensuring a meaningful sequence is also necessary to comply with Success Criterion 1.3.2:

> “_The intent of this Success Criterion is to enable a user agent to provide an alternative presentation of content while preserving the reading order needed to understand the meaning_”

![How CSS changes a meaningful reading order to match the desired formatting](https://raw.githubusercontent.com/nationalarchives/ds-judgments-frontend/main/repo_images/no_css_to_css.png?token=AD2CJS2GSY6V3DFRKCT2CQTBZGKFA)

**How to test:** 

* run the page without CSS and test that the reading order is correct (Note: this is especially important for the judgment heading where the printed order has descriptions appear to the right of what they describe)
* test the page in Reader View to ensure all elements are rendered (Note: while Reader View implementations across browsers and are not clearly specified - both in terms of what they will render and when they will provide users with the option of rendering a reader 'mode', the best chance of maximising compatibility with current and future implementations is to use valid, standards compliant HTML and structure HTML to support reading order)

## Changed default font size at different screen widths

This is a 'nice to have' for the purpose of aiding readability. CSS is used to slightly increase font size as the viewport decreases in width. On larger screen sizes the default `1rem` size is used.

## Modified the layout for smaller screens

The multi column layout of the printed judgment is not best suited to smaller digital displays. It may be beneficial to restrict this presentation to larger screen sizes. The example within the Flask application uses external CSS media queries to apply a different presentation on smaller screens. 

![How layout changes with screen size](https://github.com/nationalarchives/ds-judgments-frontend/raw/main/repo_images/media_queries.gif)

## Exposed semantic roles, where appropriate

The Judgment text page included in this document makes use of various semantic elements, including `<time>` for dates, `<address>` for addresses, `<abbr>` for abbreviations and `<q>` or `<blockquote>` for quotes. There are some cases - such as lists within the Judgment text, where a semantic element didn't seem appropriate - so some thought may be required about when/how to apply semantics. 

**How to test**: review the Judgement HTML to ensure semantic elements are used where appropriate.

## Introduced a HTML heading hierarchy that reflects document structure

Headings communicate the organization of the content on the page. Web browsers, plug-ins, and assistive technologies can use them to provide in-page navigation. The heading approach included in the HTML Judgment page within this repository: 

* Uses headings to convey and reinforce the structure of the document, including by ensuring headings are sequentially descending
* Makes use of headings to provide information and express relationships (WCAG Success Criterion 1.3.1 Info and Relationships)
* Ensures the text of headings is meaningful to users navigating the page both in and out of context (WCAG Success Criterion 2.4.6 Headings and Labels) 

> “When headings are clear and descriptive, users can find the information they seek more easily, and they can understand the relationships between different parts of the content more easily” (Understanding Success Criterion 2.4.6)

![Heading outline of example page](https://raw.githubusercontent.com/nationalarchives/ds-judgments-frontend/main/repo_images/heading_outline.png?token=AD2CJS7JWTY6RMZYJ7PKYC3BYSFWG)

**How to test:** 

* manually review the page to ensure headings represent page organisation and have been used effectively
* run the page through an automated accessibility testing tool to identify any problems with sequentially descending headings **and** 

## Included anchor links to provide quick access to (and sharing of) each paragraph over HTTP

The judgment text page within the application has the an anchor link to each paragraph. This allows any paragraph to be accessed directly from a web link. We have also used CSS animations in conjunction with the a pseudo class to subtly indicate which element has been linked to on arrival.

![Using target pseudo class with CSS animation](https://raw.githubusercontent.com/nationalarchives/ds-judgments-frontend/main/repo_images/target_animation.gif?raw=true)

## Used ARIA to hide decorative content from assistive technologies

There are a number of places where text is included in the HTML of Judgments that seems to serve only for decoration. To ensure this is not interpreted as content by assistive technologies, the Judgment text page within this repository uses ARIA to hide this from assistive technologies. 

## Externalised CSS and used the BEM methodology

In addition to significantly aiding maintainability over the medium- to long-term this will ensure a clear separation of concerns and improve performance (Note: there might be a case for inlining some critical CSS and deferring non-critical CSS resources to improve render times, but this is an optimisation that may not prove justified in the context of a page of this type). 

We would suggest all CSS is loaded via external stylesheets.

## Followed performance best practices

The judgment text page included in this repository incorporates performance best practices as identified by Lighthouse scoring 100%

## Ensured a CSP that is effective against XSS attacks

The judgment text page included in this repository has strong Content Security Policy. Since this page is unlikely to require any JavaScript, consider implementing a CSP that does not allow any JavaScript (include that which may be introduced by browser extensions) from _any_ source to run on the page. 

## Avoided justified text 

The printed Judgment text has justified content. This may not translate well to the Web because: 

> Many people with cognitive disabilities have a great deal of trouble with blocks of text that are justified (aligned to both the left and the right margins). The spaces between words create "rivers of white" running down the page, which can make the text difficult for some people to read. This failure describes situations where this confusing text layout occurs. The best way to avoid this problem is not to create text layout that is fully justified. (Understanding Success Criterion 1.4.8)

The Judgment text page within this repository has not therefore justified the content.

## (Not done yet) Image size, format and text alternatives

While this is not an image heavy page we should:

* ensure that served images match the display size on the user's screen. 
* consider using SVG versions so that rendering is improved across devices and resolutions (the existing images are quite low quality and appear to have been scanned)
* provide text alternatives for all images. Success Criterion 1.1.1 states that all non-text content that is presented to the user has a text alternative that serves the equivalent purpose. This will allow the information to be changed into other forms people need, such as large print, braille, speech, symbols or simpler language.

![Sample image included in site](https://raw.githubusercontent.com/nationalarchives/ds-judgments-frontend/main/repo_images/image.png?token=AD2CJS56P7ZCFQWUR7HCMKLBZGKIO)