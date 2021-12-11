Text builders are JSON files in data packs placed under the `text_builders` folder in your namespace.
These builders can be used in text providers.

# `minecraft:literal`
Appends a literal piece of text.

## Properties
**`literal`:** A string that represents the text.

## Example
```json
{
    "type": "minecraft:literal",
    "literal": "hello"
}
```

# `minecraft:score`
Appends a score from a scoreboard.

## Properties
**`target`:** A scoreboard name provider.\
**`score`:** The scoreboard.

## Example
```json
{
    "type": "minecraft:score",
    "target": "this",
    "score": "Example"
}
```

# `minecraft:repetition`
Appends a given text builder multiple times.

## Properties
**`count`:** A number provider. Specifies the times the string is repeated.\
**`string`:** A text builder. Specifies the string to use.

## Example
```json
{
    "type": "minecraft:repetition",
    "count": 5,
    "string": {
        "type": "minecraft:literal",
        "literal": "A"
    }
}
```
