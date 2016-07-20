# Contributing

Welcome, weary wanderer.
Sit, come, I beg you.
Wearied though you may seem,
I see a desire in you.
A need to build?
No... it's not just that.
A longing for greatness? Ah!
You've come to the right place.

## Team Composition
This is the current situation.

- Ruben Vereecken: all-around dev, initiator of the project
- [Josh](http://joshfabian.com/): Designer
- [Patrik](https://github.com/PatrikChr): His name is Patrik and he's recreating breathtaking UIs.
- Jozsi ?

We'd love your help though!
It doesn't matter if you prefer
backend, frontend, design,... lawn mowing perhaps?
It does have a refreshing smell to it.
Join us on [Slack](https://pkre.slack.com) 
([invite](https://shielded-earth-81203.herokuapp.com))
in the #enhanced channel and we'll help you figure it out!
Or just send us a PR, you know how it goes.


## In-depth TODO
### UI
- [ ] Scaffold the UI. Can be anything, Angular 2 with bootstrap, whatever.
- [ ] Create a page for displaying player details, can start out basic.
Player info will be gotten over a REST API at `/api/player`
- [ ] Create a page for basic config: turning on/off functionality.
We can hash this API out together, should be at `/api/config`
- [ ] Create a page for bulk transfer. Think on the design.
It should have at least a way of fetching all current pokemons,
then have something to multi-select them, then hit a button to transfer them.
API can be something like `GET /api/player/pokemon` for now
and `POST /api/rpc/release`, I'm thinking.

### Development
Everything you need is at the [wiki page](https://github.com/rubenvereecken/PokemonGo-Enhanced/wiki/Development).

### Current Mockups
![](https://github.com/rubenvereecken/PokemonGo-Enhanced/blob/master/img/mockup-transfer.png)
![](https://github.com/rubenvereecken/PokemonGo-Enhanced/blob/master/img/mockup-settings.png)

### Ideas
You've got an original idea?
Sure, throw it in the Issues section.
