## About this page

The `README.md` within this repository links to the current abstracted user flows and is the source of truth for how the current iteration is expected to work. This page explains how to follow that flow via the user interface. This is necessary because the Flask application - while it is a fully fledged web application with URL routing, templating and dummy data sources, it has no database or search APIs behind it. Essentially, the journeys are faked by following certain steps, which are outlined here. 

### Getting an error? The app needs provisioning

To interact with the application it will need to be provisioned. If you're getting an 'Application Error' message when visiting any of these URLs it will almost certainly need to be provisioned (speak to Gwyn to provision the application). 

## Accessing the pages shown in the flow

### Home page

The home page can be accessed at https://jdgmnts.herokuapp.com

### Open Justice License and Terms of Use page

Both these pages can be accessed from links in the footer. Both contain dummy (Lorem Ipsum) text which is presented via a redacted Web Font. 

### Link to structured search 

Structured search can be accessed via the 'More search options' link that appears below the search component on the home page

### Browse by court

Links within the browse by court section go to the results page with the selected court represented in the form. 

### Recently published judgments

Each link to a recently published judgment takes the user to a the sample Judgment text page. The see all recent judgments takes users to the results page (with order by date descending selected)

### Disambiguation page

The disambiguation page can be reached by:

* Using a search term that 'looks like' a neutral citation. You can use anything that follows the format of the one given in the helper text next to the checkbox (the regular expression used is `^\[?\d{4}\]?\s\w{4,5}\s(\d{2,4}|\w{3,4})\s?`). **In this case a message will be shown that says "Your search term appears to match the pattern of a neutral citation so we have limited results to those that have a match the neutral citation"**
* Checking the 'I'm using a neutral citation' checkbox

From both pages users have the option of accessing a fuller set of results. 

### Judgment text page

The sample judgment text page can be reached from multiple links within the application or by entering the URL https://jdgmnts.herokuapp.com/ewhc/admin/2021/3290

