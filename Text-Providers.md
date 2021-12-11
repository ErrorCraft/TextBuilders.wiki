Text providers are used to provide strings.
Currently they are only used in [text components](https://minecraft.fandom.com/wiki/Raw_JSON_text_format).

An example of a text provider in text components:
```json
{
    "text": {
        "type": "minecraft:string",
        "string": "Have some text..."
    },
    "color": "red",
    "italic": true
}
```

# `minecraft:string`
Provides a simple string.

## Properties
**`string`:** The string.

## Example
```json
{
    "type": "minecraft:string",
    "string": "hello"
}
```

# `minecraft:builder`
Provides a string from the given builder.

## Properties
**`builder`:** A resource location. Specifies the text builder to get the text from.

### Example
```json
{
    "type": "minecraft:builder",
    "builder": "namespace:path/to/builder"
}
```
