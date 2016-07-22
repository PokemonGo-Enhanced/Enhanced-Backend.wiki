Blabla let me figure out a way to preload data.
Central to the whole project right now
is that a single server instance
will serve a single player.
A server consists of both an Express server (facing the user)
and a MITM proxy server that sits between the client (Android)
and Pokemon Go (Niantic).
It will try to gather as much data as possible from the user
by listening in.

# API
As a developer, you'll need the API
to figure out what kind of data to expect.

Mostly, we base ourselves on https://github.com/AeonLucid/POGOProtos
for object definitions and just keep that format.
There are a few exceptions though,
especially in the way things are structured.
Below is a list of all calls you can perform.

Everything is formatted in JSON.

## Player
```
GET /api/player
```
Returns a rather large player object.

```
{
{
  "location": {
    "latitude": 51.16952133178711,
    "longitude": 4.403346061706543,
    "altitude": 4.841000080108643
  },
  "stats": {
    "level": 16,
    "experience": "129932",
    "prev_level_xp": "100000",
    "next_level_xp": "140000",
    "km_walked": 84.73450469970703,
    "pokemons_encountered": 400,
    "unique_pokedex_entries": 56,
    "pokemons_captured": 362,
    "evolutions": 29,
    "poke_stop_visits": 321,
    "pokeballs_thrown": 825,
    "eggs_hatched": 33,
    "big_magikarp_caught": 2,
    "battle_attack_won": 53,
    "battle_attack_total": 54,
    "battle_training_won": 14,
    "battle_training_total": 24,
    "prestige_raised_total": 2048,
    "prestige_dropped_total": 68500,
    "pokemon_deployed": 22,
    "pokemon_caught_by_type": {
      ...
    },
    "small_rattata_caught": 4
  }
}
}
```

## Pokemons
```
GET /api/pokemons
```
Returns a list of [POGOProtos.Data.PokemonData](https://github.com/AeonLucid/POGOProtos/blob/master/src/POGOProtos/Data/PokemonData.proto)

```
[
  {
    "id": "15072875712224058545",
    "pokemon_id": "RHYHORN",
    "cp": 320,
    "stamina": 73,
    "stamina_max": 73,
    "move_1": "MUD_SLAP_FAST",
    "move_2": "HORN_ATTACK",
    "height_m": 0.99407958984375,
    "weight_kg": 119.5450668334961,
    "individual_attack": 11,
    "individual_defense": 11,
    "individual_stamina": 13,
    "pokeball": 1,
    "captured_cell_id": "5171248925537992704",
    "battles_attacked": 1,
    "creation_time_ms": "1468351058335",
    "from_fort": 1
  },
...
]
```

## Items
```
GET /api/items
```
Returns an object where keys are [POGOProtos.Inventory.ItemId](https://github.com/AeonLucid/POGOProtos/blob/master/src/POGOProtos/Inventory/ItemId.proto)
and values are amounts.

```
{
  "0": {
    "item_id": "ITEM_INCUBATOR_BASIC_UNLIMITED",
    "count": 1,
    "unseen": true
  },
  "1": {
    "item_id": "ITEM_INCUBATOR_BASIC"
  },
  "2": {
    "item_id": "ITEM_REVIVE",
    "count": 24
  },
  "3": {
    "item_id": "ITEM_RAZZ_BERRY",
    "count": 37
  },
  "4": {
    "item_id": "ITEM_LUCKY_EGG",
    "count": 2
  },
  "5": {
    "item_id": "ITEM_POKE_BALL",
    "count": 36
  },
  "6": {
    "item_id": "ITEM_GREAT_BALL",
    "count": 34
  },
  "7": {
    "item_id": "ITEM_INCENSE_ORDINARY",
    "count": 3
  },
  "8": {
    "item_id": "ITEM_POTION",
    "count": 31
  },
  "9": {
    "item_id": "ITEM_SUPER_POTION",
    "count": 50
  },
  "10": {
    "item_id": "ITEM_HYPER_POTION",
    "count": 33
  },
  "11": {
    "item_id": "ITEM_TROY_DISK",
    "count": 3
  }
}
```