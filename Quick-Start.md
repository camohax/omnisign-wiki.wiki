# Quick Start

Look at a sign and run:

```
/sign command add console say Hello from a hidden command!
```

Right-click the sign — it silently runs `say Hello from a hidden command!` instead of opening the sign editor. The sign's own text is completely unaffected; write whatever label you want on it.

### A few more to try

**Shop-style sign:**
```
/sign command add console give {player} diamond 1
```

**Reboot sign with a Discord alert first:**
```
/sign discord add reboot Server is rebooting (triggered by {player})
/sign command add console stop
```

**Instant setup with no `/sign` command at all** — write on a sign:
```
[cmd]
say hello
```
(or `[pcmd]` to run as the clicking player instead of console)

For everything else, see [Command Reference](Command-Reference) and [Features](Features).
