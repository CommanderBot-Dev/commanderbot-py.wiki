## `faq`

> Allows frequently asked questions (FAQ) to be registered and queried.

### Options
- `database`: The [database configuration](https://github.com/CommanderBot-Dev/commanderbot-ext/wiki/Database-configuration). This must be set explicitly, as it otherwise defaults to an in-memory cache that does not persist data.

### Commands

#### User commands

These commands are available to all regular users.

> `faq`\
> `faqs`

Shows a list of available FAQs.

> `faq <query>`

Shows a FAQ.

> `faqs details <query>`

Shows details about a FAQ.

#### Administrator commands

These commands are available to administrators of the guild.

Note that a FAQ `key` is effectively a human-readable ID. All FAQ keys must be unique within the guild.

> `faqs add <key> <content>`

Adds a FAQ with the given `content` directly. The original message `link` will point to the message that invoke this command.

> `faqs add <key> <message_link>`

Adds a FAQ with `content` extracted from the message at `message_link`. The original message `link` will be set to `message_link`.

> `faqs remove <key>`

Removes the FAQ, after prompting for confirmation.

> `faqs modify content <key> <content>`

Sets the FAQ's content.

> `faqs modify link <key> <message_link>`

Sets the FAQ's original message link.

> `faqs modify aliases <key> [aliases...]`

Sets the FAQ's aliases. (Whitespace-delimited; use quotes `"` to escape.)

> `faqs modify tags <key> [tags...]`

Sets the FAQ's tags. (Whitespace-delimited; use quotes `"` to escape.)

> `faqs configure prefix <prefix>`

Sets the guild's FAQ prefix. This allows FAQs to be queried with the shorthand `<prefix><query>`. For example: the prefix `?` will cause the message `?foo` to return the FAQ `foo`.

> `faqs configure match <match>`

Sets the guild's FAQ match pattern (regex). If set, every message will be scanned for FAQ queries using the `match` pattern and all resulting FAQs will be returned. Empty queries will be silently ignored.