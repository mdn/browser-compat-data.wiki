# When and where
- Thursdays, 9.30 am PDT ([public MDN calendar](https://www.google.com/calendar/embed?src=mozilla.com_2d35383434313235392d323530%40resource.calendar.google.com))
- Vidyo room: mdn
- Public Vidyo room URL: https://v.mozilla.com/flex.html?roomdirect.html&key=gMM1xZxpQgqiQFNkUR3eBuHgxg 
- Backchannel chat: [irc://irc.mozilla.org/mdn](irc://irc.mozilla.org/mdn)
# Notes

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