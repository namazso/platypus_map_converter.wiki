# Map format

The map is a series of entries that change the game state. Each entry is described as a JSON object, with the following members:

`wait`

Optional, waits this many frames (the game runs at a fixed 60 fps) before running the command

`action`

The functionality to "call".

`args`

Arguments to the invocation. All arguments must always be present. All arguments are integers.

An example:

```json
{
  "wait": 200,
  "action": "saucer",
  "args": {
    "x": 700,
    "y": 200,
    "firing_chance": 50
  }
}
```

---

# Actions

## Enemies

### randSaucers

Spawn randomized saucers

`saucers`

Amount of saucers to spawn

`firing_chance`

Firing chance in percentage