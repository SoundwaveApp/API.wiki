# API

Soundwave have released a public API specifically for the MIDEM Music Hack Day!

## Auth
Contact [Hugh](github.com/hughrawlinson) (@raw on the Music Hack Day Slack) for an API key. You must include the API key as a GET parameter on API requests. 

## Methods
### Charts
These methods provide charts based on cross-service song plays.

#### Top
These are the top charts of "all time".
`https://soundwaveapi.herokuapp.com/charts?authkey=[thekeyhughgaveyou]`

#### Day
Top charts for the past 24 hours.
`https://soundwaveapi.herokuapp.com/charts/day?authkey=[thekeyhughgaveyou]`

#### Week
Top charts for the past 7 days.
`https://soundwaveapi.herokuapp.com/charts/week?authkey=[thekeyhughgaveyou]`

#### Month
Top charts for the past 4 weeks.
`https://soundwaveapi.herokuapp.com/charts/month?authkey=[thekeyhughgaveyou]`

### Scrobble stream
A websocket based firehose of all incoming scrobbles to Soundwave.
To use, subscribe to `ws://soundwave.herokuapp.com/websocket-firehose`

## Questions?
Get in touch with Hugh! @hughrawlinson just about everywhere, @raw on the MHD slack, and sitting at the table nearest the door.
