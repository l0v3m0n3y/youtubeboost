# youtubeboost
api for youtubeboost vpn service

# Example
```nim
import asyncdispatch, youtubeboost, json

let data= waitFor get_servers()

let servers = data["servers"]

for i in servers:
 echo i["host"].getStr() & ":" & $i["port"]

```

# Launch (your script)
```
nim c -d:ssl -r  your_app.nim
```
