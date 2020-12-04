### Index:
* [Lines](./Scoreboards-Lines#lines)
  * [Text](./Scoreboards-Lines#text-line)
  * [Sliding](./Scoreboards-Lines#sliding-line)
  * [Step](./Scoreboards-Lines#step-line)

***

## Lines

In scoreboard configs, lines can be declared directly under [`scoreboard-lines`](./Scoreboard-Config#lines) or under [`lines`](./Scoreboard-Config#lines-declaration).

```yaml
scoreboard-lines:
  - "&cDirectly declared line"
  - textline

lines:
  textline:
    type: TEXT
    text: "&eThis &6is &5a &cline"
    placeholders: false
```

Directly declared lines support only color codes, no placeholders or animations. To add them, lines must be declared under the `lines` section of the config as in the example above. Every line has the `type` field, which can be set to `TEXT`, `SLIDING`, or `STEP`. See down below for the explanation of every type.

### Text line

Text lines contains just a line of text. They support colors and placeholders.

**Specific-Line Fields:**  
| Field | Default Value | Explanation |
| :---: | :-----------: | :---------: |
| `text` | `""` (Empty line) | The text to be displayed. |
| `update-frequency` | `1` | How many scoreboard updates should the line update. Can be omitted. |
| `placeholders` | `false` | If text contains placeholders. Can be omitted. |

**Example:**
```yaml
lines:
  textline1:
    type: TEXT
    text: "&eThis is a line"
  textline2:
    type: TEXT
    text: "&eThis is a %player_name%"
    placeholders: true
  textline3:
    type: TEXT
    text: "&aThis is a %player_ping%"
    update-frequency: 10 # Player ping updates every 10 scoreboard updates
    placeholders: true
```

### Sliding line


### Step line


