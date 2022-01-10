This page sets out some things that might be beneficial to include in the Judgments service but which are not currently represented in the Flask application.

## Allow users to opt in to push notifications

The Service Worker API could allow users (those that _choose_ to opt in, that is) to receive push notifications when Judgments meeting their specified criteria are published. These might be faceted by court, collection or some other category.

There's a balance to be struck here (most implications of push notifications via the Service Worker API are a bit overenthusiastic and underdeliver) and careful thought would be needed to get this right.

## Explore opportunities for exposing structured data in Judgment text

It might be that there is benefit in exposing structured data within Judgment text pages.

> Contents can be made machine-processable and unambiguous by adding organized (structured) data to the web sites, as markup annotations or as dedicated external metadata files, and linking them to other, related structured datasets. Among other benefits, structured data files support a much wider range of tasks than conventional web sites and are far more efficient to process. <br>_Mastering "Structured Data on the Semantic Web: From HTML5 Microdata to Linked Open Data", By Leslie F. Sikos Ph.D_

It might also be worth exploring how this might impact (or improve) the presentation of judgment text pages within search engine rich snippets etc.

## Use progressive enhancement to dynamically update form choices in response to user action

In the Flask application it is possible for users to reach zero results by choosing incompatible courts and collections. By using JavaScript as a progressive enhancement it should be possible to limit choices to those that are compatible with those made previously. Again, this needs to be applied with care so as to avoid becoming a frustration for users who cannot understand why they cannot see all available options or know how to undo a previous choice that is limiting their current options.

## Tailor the judgment text page presentation for users that appear to be new 

It might be beneficial to add some introductory content to judgment text pages to help orientate users that appear to have landed from an external search engine result (and to hide this content from users who are likely to be familiar with the system already). This might be achieved in a number of ways (one of which is to use cookies, another might be to include a parameter in internal links - there are trade-offs for either). 

