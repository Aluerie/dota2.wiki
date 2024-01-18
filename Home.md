Welcome to the Aluerie's dota2 repository wiki!

## What this forks brings ?

Currently I just updated [dota_gcmessages_client_watch.proto](https://github.com/Aluerie/dota2/blob/master/protobufs/dota_gcmessages_client_watch.proto) file and its related python bindings. 

I need this to have proper fields in updated protobuf messages for [AluBot](https://github.com/Aluerie/AluBot) discord bot usage.

Maybe more coming soon. 

## Makefile struggle

Okay, unfortunately, makefile doesn't really work cross-platform so here are some instuctions if you ever struggle with it again. For some reason *-filters from original Makefile just don't work on my PC and idk/idc enough to solve this (help me anybody if you know the solution pls). 

So here is the chain of commands to fetch and compile your desired protos. If any package is missing install it from Admin's terminal with `choco install <something>`

pb_fetch:
```ps1
wget -nv --backups=1 --show-progress -P ./protobufs/ https://github.com/SteamDatabase/GameTracking-Dota2/raw/master/Protobufs/dota_gcmessages_client_watch.proto
rm -force ./protobufs/*.1
sed -i '1s/^/syntax = "proto2"\;\npackage dota\;\n/' protobufs/dota_gcmessages_client_watch.proto
sed -i 's/\(optional\|repeated\) \.\([A-Z]\)/\1 dota.\2/' protobufs/dota_gcmessages_client_watch.proto
sed -i 's/cc_generic_services/py_generic_services/' protobufs/dota_gcmessages_client_watch.proto
```

For compile grab protoc3 exe from https://github.com/protocolbuffers/protobuf/releases/tag/v3.20.1 and put it into root folder

pb_compile:
```ps1
./protoc.exe --python_out ./dota2/protobufs/ --proto_path=./protobufs "./protobufs/dota_gcmessages_client_watch.proto";
sed -i '/^import sys/! s/^import /import dota2.protobufs./' dota2/protobufs/dota_gcmessages_client_watch_pb2.py
```
