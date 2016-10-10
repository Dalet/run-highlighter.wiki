## Variables

Variable   | Description | Example | Result
--------   | ------------| ----------- | ------ 
`$realtime`| Real time | `done in $realtime RTA`  | `done in 1:15:21 RTA`
`$gametime`| Game time  (replaced by real time if inexistent) | `done in $gametime IGT` | `done in 12:59 IGT`
`$game`    | Game name  | `$game speedrun done in $gametime` | `Zelda speedrun done in 4:20`
`$category`| Category name | `$game speedrun ($category)` | `Zelda speedrun (Any%)`
`$segment` | Segment name (empty if highlighting a full run) | `$game - $segment in $gametime` | `Skyrim - Helgen in 0:50`


## Blocks

### `[ifIGT]` and `[ifNotIGT]`

`[ifIGT]<text here>[/ifIGT]` text inside the block will be shown only if the run was timed with IGT (In Game Time).

`[ifNotIGT]<text here>[/ifNotIGT]` text inside the block will be shown only if the run was **NOT** timed with IGT.

Example:
```
speedrun in $gametime [ifIGT]IGT ($realtime real time)[/ifIGT][ifNotIGT]RTA[/ifNotIGT]
```

Results:

| Run with IGT | Run without IGT |
| ------------ | --------------- |
|`speedrun in 18:10 IGT (1:26:44 real time)` | `speedrun in 1:26:44 RTA` ($gametime is replaced by real time when there is no IGT) |