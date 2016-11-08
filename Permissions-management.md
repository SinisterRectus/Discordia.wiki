Discordia uses a Permissions class and some higher-level methods to help with managing Discord permissions.

## Permissions Class

Instances of the Permissions class store an integer value. Instead of manipulating the values directly, you can use human-readable strings that represent each permission value. In Discordia, these are:

| Name                | Value      | Type    |
|---------------------|------------|---------|
| createInstantInvite | 0x00000001 | general |
| kickMembers         | 0x00000002 | general |
| banMembers          | 0x00000004 | general |
| administrator       | 0x00000008 | general |
| manageChannels      | 0x00000010 | general |
| manageGuild	      | 0x00000020 | general |
| addReactions        | 0x00000040 | text    |
| readMessages        | 0x00000400 | text    |
| sendMessages        | 0x00000800 | text    |
| sendTextToSpeech	  | 0x00001000 | text    |
| manageMessages      | 0x00002000 | text    |
| embedLinks          | 0x00004000 | text    |
| attachFiles         | 0x00008000 | text    |
| readMessageHistory  | 0x00010000 | text    |
| mentionEveryone     | 0x00020000 | text    |
| useExternalEmojis	  | 0x00040000 | text    |
| connect             | 0x00100000 | voice   |
| speak               | 0x00200000 | voice   |
| muteMembers         | 0x00400000 | voice   |
| deafenMembers       | 0x00800000 | voice   |
| moveMembers         | 0x01000000 | voice   |
| useVoiceActivity    | 0x02000000 | voice   |
| changeNickname      | 0x04000000 | general |
| manageNicknames     | 0x08000000 | general |
| manageRoles         | 0x10000000 | general |
| manageWebhooks      | 0x20000000 | general |
| manageEmojis        | 0x40000000 | general |

For example, if you want to create a permissions object that has some permissions enabled. You can do the following:
```lua
local permissions = discordia.Permissions()

permissions:enable('sendMessages')
permissions:enable('kickMembers')
permissions:enable('moveMembers')
```
You can also enable or disable, or check multiple permissions all at once:
```lua
local permissions = discordia.Permissions()

permissions:enable('sendMessages', 'kickMembers', 'moveMembers')
permissions:disable('kickMembers')

print(permissions:has('sendMessages')) -- true
print(permissions:has('kickMembers')) -- false
print(permissions:has('sendMessages', 'kickMembers')) -- false
```

----

*This permissions guide is currently unfinished. For more information, see:*

- [[Permissions]]
- [[PermissionOverwrite]]
- [[Role]]
