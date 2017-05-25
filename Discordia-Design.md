
This page may be used to plan and design future versions of Discordia.

----

## Cache style I - Direct Access

- no need to generate and document multiple named methods per object per class
- different from prior discordia code
- may conflict with the "class.property" / "class:getProperty" format of discordia
  - can simplify this by removing the automatic generation of "get/set" methods

```lua
local n = guild.roles.count -- count objects

local role = guild.roles:get('1234567890') -- get by ID directly

local role = guild.roles:find(fn) -- find with predicate

-- iter method used to iterate over objects
for role in guild.roles:iter() do
	print(role.name)
end

-- findAll iterator with predicate
for role in guild.roles:findAll(fn) do
	print(role.name)
end
```

### Scenario A: Obtaining objects by keys other than id

#### Option 1: just use find or findAll, which already exist

- simplifies library code and docs, but may be harder to use for some users

#### Option 2: Use get with a key
- easier to use, but complicates library code
- equates "get" with "getting", but obscures the usage of "get(id)"

```lua
local role = guild.roles:get('name', 'new role')

for role in guild.roles:getAll('name', 'new role') do
	print(role.name)
end
```

#### Option 3: Use find with an key
- easier to use, but complicates library code
- leaves the plain "get(id)" method simple, but obscures the usages of "find(fn)"

```lua
local role = guild.roles:find('name', 'new role')

for role in guild.roles:findAll('name', 'new role') do
	print(role.name)
end
```

### Scenario B: Obtaining objects by name

#### Option 1: Use any of the above options for Scenario A

#### Option 2: Adapt get method to lookup by name if a non-numeric string is passed
- pros:
  - easy to use since a lot of lookups are by id or name
- cons:
  - complicates library code
  - objects can have numerical names, which would be confused with ids
    - for example: guild.roles:get('1234') would get by id only
	- would not be an issue if id type is changed to LL
  - incorrect assumptions that may be made based on the method format:
    - objects are stored by name
    - all objects have a name
    - names are unique to each object

```lua
local role = guild.roles:get('new role')
```

----

## Cache Style II - Indirect Access
- matches original discordia style
- complicates docs and code by generating a lot of methods and properties
- may conflict with the "class.property" / "class:getProperty" format of discordia
  - can simplify this by removing the automatic generation of "get/set" methods

```lua
local n = guild.roleCount -- count objects

local role = guild:getRole('1234567890') -- get by ID directly

local role = guild:findRole(fn) -- find with predicate

-- method iterator
for role in guild:getRoles() do
	print(role.name)
end

-- findAll iterator with predicate
for role in guild:findRoles(fn) do
	print(role.name)
end
```

### Scenario A: Obtaining objects by keys other than id

#### Option 1: Just use findObject or findObjects, which already exist
- simplifies library code and docs, but may be harder to use for some users

#### Option 2: Use get with an key
- easier to use, but complicates library code
- equates "get" with "getting", but obscures the usage of "getObject(id)"

```lua
local role = guild:getRole('name', 'new role')

for role in guild:getRoles('name', 'new role') do
	print(role.name)
end
```

#### Option 3: Use find with an key
- easier to use, but complicates library code
- leaves the plain "getObject(id)" method simple, but may be confusing at first

```lua
local role = guild:findRole('name', 'new role')

for role in guild:findRoles('name', 'new role') do
	print(role.name)
end
```

### Scenario B: obtaining objects by name

#### Option 1: Use any of the above options for scenario A

#### Option 2: Adapt get method to lookup by name if a non-numeric string is passed
- pros:
  - easy to use since a lot of lookups are by id or name
- cons:
  - complicates library code
  - objects can have numerical names, which would be confused with ids
    - for example: guild:getRole('1234') would get by id only
	- would not be an issue if id type is changed to LL
  - incorrect assumptions that may be made based on the method format:
    - objects are stored by name
    - all objects have a name
    - names are unique to each object

```lua
local role = guild:getRole('new role')
```
