Discordia uses a Permissions class and some higher-level methods to help with managing Discord permissions.

You may want to read [Discord's guide on permissions](https://discordapp.com/developers/docs/topics/permissions), too.

## Permissions Class

Instances of the Permissions class store an integer value, and information is extracted from this using bitwise operations.

You can do the bitwise operations manually, but this is not necessary. The Permissions class allows you to use text strings that represent each permission value. In Discordia, these are:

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

For example, let's say you want to create a permissions object that has some permissions enabled. You can do the following:
```lua
local permissions = discordia.Permissions()

permissions:enable('sendMessages')
permissions:enable('kickMembers')
permissions:enable('moveMembers')
```
or you can enable, disable, or check multiple permissions all at once:
```lua
local permissions = discordia.Permissions()

permissions:enable('sendMessages', 'kickMembers', 'moveMembers')
permissions:disable('kickMembers')

print(permissions:has('sendMessages')) -- true
print(permissions:has('kickMembers')) -- false
print(permissions:has('sendMessages', 'kickMembers')) -- false
```
There are other methods that you can use to interact with permissions. See the [[Permissions]] page for a summary of properties and methods.

## Role Class

Amongst other properties, Role objects have a `permissions` property that, when accessed, returns a Permissions object. It can be manipulated as described above, and then set to the role:
```lua
local permissions = role:getPermissions()

permissions:enable('readMessages')
permissions:disable('sendMessages', 'speak')

role:setPermissions(permissions)
```
There are also shortcuts to modify permissions if you do not want to do it manually:
```lua
role:enablePermissions('readMessages')
role:disablePermissions('sendMessages', 'speak')
```
The shortcut method is easier, but makes an HTTP request every time you enable or disable permissions. The manual method is more involved, but only makes one HTTP request when you finally set the object.

There is also a shortcut to check whether permission are enabled:
```lua
if role:permissionsAreEnabled('sendMessages', 'speak') then
	print('Success!')
end
```
**Note:** This does not do implicit permission checks! It does not consider role hierarchy or higher permissions like `administrator`. You would need to explicitly check for these cases.

Checking for enabled permissions can also be done manually. HTTP requests are not needed in either case, but manual checking would still be more performant for complicated checks since the permissions object would only be created once:
```lua
local permissions = role:getPermissions()
if permissions:has('sendMessages', 'speak') or permissions:has('administrator') then
	print('Success!')
end
```
There are other methods that you can use to interact with roles. See the [[Role]] page for a summary of properties and methods.

## PermissionOverwrite Class

In addition to per-role permissions, Discord has per-channel permissions. These are represented by a permission overwrite, and their values do overwrite (override) the permissions set by roles.

An overwrite can exist for a guild role or guild member and each individual permission setting can be either allowed, denied, or cleared (neither). Total allowed and denied permissions are represented as Permissions objects and can be manipulated as described above:
```lua
local allowed = overwrite:getAllowedPermissions()
local denied = overwrite:getDeniedPermissions()

denied:enable('sendMessages')
overwrite:setDeniedPermissions(denied)
```
You can also use shortcut methods like you can do with roles:
```lua
overwrite:allowPermissions('readMessages', 'sendMessages')
overwrite:denyPermissions('manageMessages')
print(overwrite:permissionsAreAllowed('readMessages')) -- true
print(overwrite:permissionsAreDenied('sendMessages'))-- false
```
Permissions can also be neither allowed nor denied:
```lua
overwrite:clearPermissions('readMessages', 'sendMessages')
print(overwrite:permissionsAreCleared('readMessages')) -- true
```
Again, checking whether an overwrite allows or denies permissions is an explicit check. Like for roles, these checks will not consider any external conditions such as guild ownership or administrative roles.
