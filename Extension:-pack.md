# `pack`

> Compile messages into data packs and resource packs.

## Options

- `timeout`: The maximum number of seconds that builds are allowed to run for. Defaults to 5 seconds.
- `<beet config option>`: Edit the [`beet`](https://github.com/mcbeet/beet) configuration used by the bot.

## Commands

The extension provides a single `pack` command that doesn't take any argument. The command is available to all users.

Examples usage:

    .pack
    `@function demo:foo`
    ```
    say hello
    ```

The message is interpreted by [`lectern`](https://github.com/mcbeet/lectern) to extract data pack and resource pack fragments. Note that the extension doesn't run the build on the main thread so the bot should remain responsive even if someone is generating huge data packs or resource packs.

## Beet plugins

You can use `beet` plugins to customize the build process. For example, if you want to use the syntactic extensions provided by the `beet.contrib.hangman` plugin you can configure the bot like this:

```json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "pipeline": ["beet.contrib.hangman"],
        "meta": {
          "hangman": {
            "match": ["*"]
          }
        }
      }
    }
  ]
}
```

This allows the bot to understand messages like these:

    .pack
    `@function demo:foo`
    ```
    execute as @a run commands
        say hello
        say world
    ```

Note that you can use the `extend` option to separate the `beet` config into its own file. This also allows the bot to automatically reload the `beet` config if you change it.

```json
// bot.json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "extend": ["beet.json"]
      }
    }
  ]
}
```

```json
// beet.json
{
  "pipeline": ["beet.contrib.hangman"],
  "meta": {
    "hangman": {
      "match": ["*"]
    }
  }
}
```

## Plugin whitelist

To turn messages into data packs and resource packs, the command feeds untrusted input into the `beet` pipeline. This is usually fine, however `lectern` has a `@require` directive that can include extra plugins dynamically. You can restrict the plugins available by specifying the `whitelist` option:

```json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "whitelist": ["commanderbot_ext.ext.pack.pack_generate"]
      }
    }
  ]
}
```

Note that you'll always need to whitelist `commanderbot_ext.ext.pack.pack_generate` as it's required by the bot. Of course if you add other plugins to the pipeline you need to add them to the whitelist as well.

```json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "whitelist": [
            "beet.contrib.hangman",
            "commanderbot_ext.ext.pack.pack_generate"
        ],
        "pipeline": ["beet.contrib.hangman"],
        "meta": {
          "hangman": {
            "match": ["*"]
          }
        }
      }
    }
  ]
}
```

## Enabling templates

The `beet.contrib.render` plugin lets you process messages with [Jinja](https://jinja.palletsprojects.com/). This can be really useful but really unsafe too. By default there's no mitigation that prevents Jinja from running malicious input. Therefore, you should only activate templates with the `beet.contrib.template_sandbox` plugin to enable the [Jinja Sandbox](https://jinja.palletsprojects.com/en/2.11.x/sandbox/).

```json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "whitelist": [
          "beet.contrib.template_sandbox",
          "beet.contrib.render",
          "commanderbot_ext.ext.pack.pack_generate"
        ],
        "require": ["beet.contrib.template_sandbox"],
        "pipeline": ["beet.contrib.render"],
        "meta": {
          "render": {
            "data_pack": {
              "functions": ["*"]
            }
          }
        }
      }
    }
  ]
}
```

The `beet.contrib.template_sandbox` plugin resets the template environment so it must be executed before the `beet.contrib.render` plugin by using the `require` option.

With the sandbox in place, everything should now be fine. The only thing to watch out for is that people can still try to slow the host machine down by generating huge data packs or resource packs:

    .pack
    `@function demo:foo`
    ```
    #!for i in range(100000)
    #!for j in range(100000)
    say {{ i + j }}
    #!endfor
    #!endfor
    ```

You can adjust the `timeout` option to stop processing abusive messages:

```json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "timeout": 3,
        "whitelist": ["commanderbot_ext.ext.pack.pack_generate"]
      }
    }
  ]
}
```

By default the build stops if a message takes more than 5 seconds to process. When adjusting the timeout keep in mind that `lectern` supports including files from urls so if you care about being able to use this feature you should use a timeout that gives `lectern` enough time to download remote files.

## Example setup

The following example shows how to enable templating alongside other features that might be interesting for processing messages. It uses a custom timeout and a separate `beet.json` for configuring the pipeline.

```json
// bot.json
{
  "command_prefix": ".",
  "extensions": [
    {
      "name": "commanderbot_ext.ext.pack",
      "options": {
        "timeout": 3,
        "extend": ["beet.json"]
      }
    }
  ]
}
```

```json
// beet.json
{
  "whitelist": [
    "beet.contrib.template_sandbox",
    "beet.contrib.inline_function",
    "beet.contrib.inline_function_tag",
    "beet.contrib.render",
    "beet.contrib.hangman",
    "beet.contrib.scoreboard",
    "commanderbot_ext.ext.pack.pack_generate"
  ],
  "require": [
    "beet.contrib.template_sandbox",
    "beet.contrib.inline_function",
    "beet.contrib.inline_function_tag"
  ],
  "pipeline": [
    "beet.contrib.render",
    "beet.contrib.hangman",
    "beet.contrib.scoreboard"
  ],
  "meta": {
    "render": {
      "data_pack": {
        "functions": ["*"]
      }
    },
    "hangman": {
      "match": ["*"]
    }
  }
}
```

First, the `whitelist` includes all the plugins specified in the config file, plus the one used by the bot. Then in the `require` option we're using the template sandbox to make it safe to enable templating, as well as two plugins that provide `#!function` and `#!tag` in templates. In the pipeline, we start by rendering templates, then we fold hanging indents in function files with the `hangman` plugin, and finally the `scoreboard` plugin takes care of adding objectives generated with `generate_objective()` to the data pack.