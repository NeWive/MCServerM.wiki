## Welcome to the MCServerM wiki!

### Cmd Types

- `backup [tips]`

> tips: String type

- `rollback [slot_index]`

> slot_index: Number type

- ~`stop_timer`~

- `slot_list`

- `gugulist`

options: 

> add [content]

> list

> done [id(int type, range from 0 to xx)]


### JSON Format

```json
{
    "cmd": "cmd_name",
    "args": [],
    "from": "the name of the user executing the cmd"
}
```


