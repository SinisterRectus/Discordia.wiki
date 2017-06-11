
This page may be used to plan and design future versions of Discordia.

----

Primary Iterables

| parent | iterables | initial source | update source | objects auto-update | collections auto-update |
|--------|-----------|----------------|---------------|---------------------|-------------------------|
| Client | guilds | ready event | objects create, update, and delete via gateway | yes | yes |
| Client | private channels | ready event | objects create, update, and delete via gateway | yes | yes |
| Client | group channels | ready event | objects create, update, and delete via gateway | yes | yes |
| Guild | text channels | guild data | objects create, update, and delete via gateway | yes | yes |
| Guild | voice channels | guild data | objects create, update, and delete via gateway | yes | yes |
| Guild | roles | guild data | objects create, update, and delete via gateway | yes | yes |
| Guild | members | guild data | objects create, update, and delete via gateway | yes | yes |
| Message | reactions | message data | objects create, update, and delete via gateway | yes | yes |
| Guild | emojis | guild data | the array of all objects updates via gateway | yes | yes |
| TextChannel | permission overwrites | channel data | the array of all objects updates via gateway | yes | yes |
| TextChannel | message history | http | objects create, update, and delete via gateway | yes | maybe, via gateway |
| TextChannel | cached messages | http | objects create, update, and delete via gateway | yes | yes |
| TextChannel | pinned messages | http | objects have update event, but no data is provided | yes | maybe, via gateway and http |
| Guild | webhooks | http | objects have update event, but no data is provided | no | maybe, via http |
| GuildTextChannel | webhooks | http | objects have update event, but no data is provided | no | maybe, via http |
| Guild | invites | http | no gateway event | no | no |
| GuildChannel | invites | http | no gateway event | no | no |
| Client | users | various | presence update, various events for adding and removing, but no explicit creations or deletions (Client user, Message author, PrivateChannel recipient, GroupChannel recipients, Message mentions, Guild banned users, Member users) | maybe | maybe |

Secondary Iterables

| parent | iterables | initial source | primary | update source | objects auto-update | collections auto-update |
|--------|-----------|----------------|---------|---------------|---------------------|-------------------------|
| GroupChannel | recipients | channel data | Client users | objects add and remove over gateway | maybe | yes |
| Guild | banned users | http | Client users | objects add and remove over gateway | maybe | yes |
| Reaction | users | http | Client users | objects add and remove over gateway | maybe | yes |
| Message | mentioned users | message data | Client users | the array of all objects updates via gateway | yes | yes, with complexity |
| Message | mentioned roles | message data | Guild roles | an array of ids updates via gateway, the objects are dynamically selected | yes | yes, with some complexity |
| Message | mentioned text channels | message data | Guild text channels | an array of ids updates via gateway, the objects are dynamically selected | yes | yes, with complexity |
| Member | roles | Member data | Guild roles | an array of ids updates via gateway, the objects are dynamically selected | yes | yes, with complexity |
| GuildVoiceChannel | members | guild data | Guild members | the objects are dynamically selected | yes | yes, with complexity |
| User | mutual guilds | ready event | Client guilds | the objects are dynamically selected | yes | yes, with complexity |
