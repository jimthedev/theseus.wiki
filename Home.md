## How to create a meeting

Please use Youtube Hangouts on Air to run & record your meeting https://support.google.com/youtube/answer/7083786?hl=en

## How to add meeting notes to this page

 - Edit the page and **put your notes in the Meeting Notes section above the previous meeting notes** (hint: copy the previous meeting to reuse formatting. 
 - The latest meeting notes should always be at the top of the page.  
 - To quickly get the current time at the beginning of your meeting run `(new Date()).toISOString();` in your browser console (all times GMT ISO8601 to allow for people around the globe).

## Meeting Notes

### Project Kickoff Meeting

Medium: Google Hangout
Datetime: 2017-09-03T01:00:00.000Z
Attendees: @jimthedev, @mattouille
Recording URL: N/A (will record next time)

#### Summary
 
##### Meta

 - Meeting was not recorded due to being on regular hangouts (next one will be recorded). 
 - 46 people currently in the Slack, decent interest so far, will have to overcome skepticism of FOSS.
 - Meeting was on a Saturday night, may need to talk about if that continues to be a good time.
 - Generally speaking we're going to be someone more opinionated in our implementations in key areas knowing that this is open source and people can always PR a plugin system.

##### Prioritized High Level Plan

 1. CRM
 1. Billing (w/limited reporting and auditing)
 1. Boards & Tickets
 1. Customer Portal

##### Infrastructure / Load

 - Email flow is critical. Our service needs to be able to interface with it easily and reliably. Initially we require and recommend using SendGrid or other hosted services for batch email send. It is too easy to get blacklisted and not worth the downtime if your business is blacklisted.
 - We discussed having customer portal need to be able to potentially scale separately from the PSA itself. Is your PSA app really where you want 1000 of angry customers refreshing? Ideally it'd be static or at least independently scaleable. This would ideally be very easy run in AWS/Google Cloud Platform or others since it is going to be customer facing. It will be able to be run on prem for customers who want to manage that themselves.
 - PSA itself is going to be able to be run on prem but again we'd like to be able to bring it up into an aws vpn if needed. That said, we'll focus more on this being able to be run on-prem since it isn't customer facing.
 - We've expressed generally that we're interested in GraphQL for the backend to let us iterate quickly & to have clear typed domain model.

##### Apps

 - PSA Backend Django / Graphql
 - PSA Desktop Electron
 - PSA Native App (React Native)
 - Customer Portal Web App

##### Branding

 - Will keep the name Theseus for now. If rebranding is strategically useful then we will do it. Open to ideas for new name.

##### Feature 0: CRM 

 - Since this is at the top of our list, we need to focus on creation of stories around the CRM.
 - Need to solicit CRM critical features from the community.
 - Once we have a few stories we can start on some mockups to get more community interest

#### Action items / Decisions

##### Immediate

 - @jimthedev to send meeting notes.
 - The next meeting will be recorded in Hangouts on Air, every two weeks repeating.
 - @jimthedev to poll community for CRM features/stories https://theseus.canny.io/feature-requests

##### Until next meeting

 - Once CRM stories land @jimthdev to do mockups
 - @mattouille to work on backend CRM models & basic email integrations w/sendgrid or other
 - @mattouille to investigate SAML
 - @mattouille to continue to learn / work with GraphQL

##### Need from community

 - More developers needed
 - Designer / mockups person needed
 - CRM user stories needed immediately
 - Billing user stories needed soon
 - Nice to have someone to work on creative for this thing (design, marketing, branding, video, social etc).
  


