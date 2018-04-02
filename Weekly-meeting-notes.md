# When and where
- Thursdays, 9.30 am PDT ([public MDN calendar](https://www.google.com/calendar/embed?src=mozilla.com_2d35383434313235392d323530%40resource.calendar.google.com))
- Vidyo room: mdn
- Public Vidyo room URL: https://v.mozilla.com/flex.html?roomdirect.html&key=gMM1xZxpQgqiQFNkUR3eBuHgxg 
- Backchannel chat: [irc://irc.mozilla.org/mdn](irc://irc.mozilla.org/mdn)
# Notes

**Notes have moved to [MDN BCD Meeting Notes](https://docs.google.com/document/d/1yScKs5dXWcx4zmA1sUdzfY5rnJcsSNPOGGRXot6wIvw/edit) (Google Docs)**

## 6 July 2017

### Applause for... 
- new first time contributor @florbraz.

### Done this week
- Merged 5 PRs updating WebExtension compat data
- Merged 1 PR updating JS compat data
- Florian (@Elchi3) hold a session at the Mozilla SF all hands about BCD’s current status https://docs.google.com/presentation/d/10H3sgWpvG1WnGBePnCGVzMKG6uPDCGkgXd-vQI0rPng/edit#slide=id.p 
- @JeremiePat updated the `npm test` command to take an optional file/path argument to allow testing a subset of the data only.

### Migration status this week
- Pages using compat data from package: **~1017 (up 194)**
- Pages using static compat table: **~4896 (down 190)**

### Feedback/discussion needed
- Will (@wbamberg) to re-open order issue to actually implement ordering/validation.

### Review needed
- Florian to review HTML PR

### Next steps
- Florian continues to work on migrating JS compat data
- In process of hiring a contractor to help migrating data
- Still need to update the [MDN contributor guide for compat data](https://bugzilla.mozilla.org/show_bug.cgi?id=1372940)

### Q3 plan
The new quarter for MDN staffs started. Here is what we're trying to do this quarter:
- Finish data migration. JS, CSS, APIs are priority
- Stretch: Work on additional data validation, like valid browser versions, alphabetic sorting.
- Stretch: Compat table redesign


## 22 June 2017

### Applause for... 
- @snoack for contributing so many WebExtension compat data PRs! :tada: 
- 2 new first time contributors

### Done this week
- Merged 20 PRs updating WebExtension compat data
- Merged 2 PRs updating API compat data
- Merged 1 PR updating CSS compat data
- Merged 3 PRs updating JS compat data
- Renamed "obsolete" to "deprecated"
- Published third alpha to npm

### Migration status this week
- Pages using compat data from package: ~823 (same)
- Pages using static compat table: ~5086 (up 23)

### Feedback/discussion needed
- [Ordering of features](https://github.com/mdn/browser-compat-data/issues/264)
  - Seems like sorting by alphabet is the easiest and less controversial rule
  - We need _a_ rule.
- [Deprecated vs. obsolete](https://github.com/mdn/browser-compat-data/issues/265)
  - We’re decided. Ship it!
  - Florian to open discourse thread to discuss potential MDN policy change (formerly have the BCD policy on MDN, too).
- Should we migrate strictly what’s in the wiki or at best guess?
  - Florian thinks that our mobile data in the wiki is outdated as no one clicks on the hidden tab.
  - Fact-checking slows us down.
  - If in doubt using `null` is always good.
  - We'll see how it goes in the next few weeks.

### Review needed
- 0 PRs right now :)
- More JS compat data incoming
- Likely more webextension PRs incoming

### Next steps:
- Florian continues to work on migrating more JS compat data
- Presenting project status / session about BCD at SF work week
- We need to update the [MDN contributor guide for compat data](https://bugzilla.mozilla.org/show_bug.cgi?id=1372940)
  - New pages shouldn't use the static wiki tables anymore
### Tools integration
- Firefox Devtools discourse thread on a "[Compatibility tool](https://discourse.mozilla-community.org/t/browser-compatibility-tool/16229)".


## 15 June 2017

### Applause for... 
- 5 first time contributors \o/

### Done this week
- Merged 7 PRs updating WebExtension compat data
- Merged 4 PRs updating HTTP compat data
- Merged 2 PRs updating API compat data.
- Merged BCD #212: Doc updates
- Merged BCD #240: Add npm test to check code style and to validate against schema
### Migration status this week
- Pages using compat data from package: ~823 (up 3)
- Pages using static compat table: ~5063 (down 14)
### Feedback/discussion needed
- BCD #195: Should notes only be of type array?
- BCD #205: Syntax for multiple support entries / versions
- BCD #233: Custom exports for custom aggregate tables
  - see Will's answer, "group data" is likely useful for other things like sidebars and should be in mdn/data
- BCD #238: Organize json files into directories
  - not a problem yet, deferring to later
- BCD #241: Should subfeatures require their own entry each?
  - yes, they should.
### Review needed
- BCD #243: Import compatibility information from Chrome documentation
### Next steps & decisions
- Florian starts work on migrating JS compat data
- Florian to publish a new npm package every week after this meeting.

## 8 June 2017
### Done this week
- Second alpha npm package published \o/
- Removed Servo from the data
- Many WebExtension data updates
- We fixed MDN to be able to retrieve updated npm packages
### Migration status this week
- Pages using compat data from package: ~820
- Complete sections: WebExtensions, HTTP, WebGL.
- Pages using static compat table: ~5079
### Feedback needed
- BCD #195: Should notes only be of type array? 
- BCD #205: Syntax for multiple support entries / versions
- BCD #233: Custom exports for custom aggregate tables
### Review needed
- BCD #212: Doc updates
### Next steps
- Florian starts work on migrating JS compat data
- We should create a more solid test environment for travis and npm test