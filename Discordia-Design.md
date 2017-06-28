
This page may be used to plan and design future versions of Discordia.

----

Primary Iterables

| parent | iterable | update source | type |
|--------|-----------|----------------|---------------|---------------------|-------------------------|------|
| Client | guilds | objects create, update, and delete via gateway | Cache |
| Client | private channels | objects create, update, and delete via gateway | Cache |
| Client | group channels | objects create, update, and delete via gateway | Cache |
| Guild | text channels | objects create, update, and delete via gateway | Cache |
| Guild | voice channels | objects create, update, and delete via gateway | Cache |
| Guild | roles | objects create, update, and delete via gateway | Cache |
| Guild | members | objects create, update, and delete via gateway | Cache |
| Message | reactions | objects create, update, and delete via gateway | Cache |
| Guild | emojis | the array of all objects updates via gateway | Cache |
| TextChannel | permission overwrites | the array of all objects updates via gateway | Cache |
| TextChannel | messages | various | WeakCache
| Client | users | various | WeakCache |

Secondary Iterables

| parent | iterable | update source | type |
|--------|-----------|----------------|---------------|---------------------|-------------------------|------|
| GroupChannel | recipients | objects add and remove over gateway | SecondaryCache |
| Message | mentioned users | the array of all objects updates via gateway | ArrayIterable (stores array of users) |
| Message | mentioned roles | an array of ids updates via gateway, the objects are dynamically selected | ArrayIterable (mapped to guild roles) |
| Message | mentioned channels | an array of ids updates via gateway, the objects are dynamically selected | ArrayIterable (mapped to all channels) |
| Member | roles | an array of ids updates via gateway, the objects are dynamically selected | ArrayIterable (mapped to guild roles) |
| GuildVoiceChannel | members | the objects are dynamically selected |
| User | mutual guilds | the objects are dynamically selected |

HTTP Iterables

| parent | iterable | update source |  type |
|--------|-----------|----------------|---------------|---------------------|-------------------------|------|
| TextChannel | message history | objects update and delete via gateway |
| TextChannel | pinned messages | collection has an update event, but no data is provided |
| Guild | banned users | objects add and remove over gateway |
| Reaction | users | objects add and remove over gateway |
| Guild | webhooks | objects have update event, but no data is provided |
| GuildTextChannel | webhooks | objects have update event, but no data is provided |
| Guild | invites | objects never update |
| GuildChannel | invites | objects never update |
