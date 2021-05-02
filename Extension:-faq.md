## `faq`

> Allows adding custom faqs which can be easily shown using a custom prefix.

## Options
- `prefix`: The prefix that faqs can be invoked with - sending `?foo` with prefix `?` will show the faq `foo`
- `database`: The [database configuration](https://github.com/CommanderBot-Dev/commanderbot-ext/wiki/Database-configuration). This must be set explicitly, as it otherwise defaults to an in-memory cache that does not persist data.

## Commands

### User commands

These commands are available to all regular users.

> `faq`  
`faqs`

Shows a list of available faqs.

> `<prefix><query>`  
`faq <query>`

Shows an faq.

> `faqs details <query>`

Shows details about an faq.

### Administrator commands

These commands are available to administrators of the guild.

> `faqs add <name> <content>`

Adds an faq called `name`, with the content `content`. If `faqs details` is run on the faq, it will point to this message as the "message".

> `faqs add <name> <message_link>`

Adds an faq called `name`, with the content in the `message_link`. If `faqs details` is run on the faq, it will point to the linked message.

> `faqs remove <name>`

Removes the `name` faq (after a confirmation).

> `faqs modify aliases <name> [aliases...]`

Sets faq `name`'s aliases.

> `faqs modify content <name> ...`

Changes faq `name`'s content in the same way `faqs add` works.

> `faqs modify link <name> <link>`

Sets faq `name`'s link to `link`.

> `faqs modify tags <name> [tags...]`

Sets faq `name`'s tags to `tags`.

> `faqs configure prefix <prefix>`  
`faqs cfg prefix <prefix>`

Sets the prefix to `prefix`.