At first sync the source code between a pod and your local directory.

```
$ export POD_NAME=dotnetcoredemo-1-xxxxx
$ oc rsync $POD_NAME:/opt/app-root/src ./
```

Then install vsdbg. The vsdbg is renamed from clrdbg.

- https://github.com/OmniSharp/omnisharp-vscode/releases/tag/v1.8.0
- https://github.com/OmniSharp/omnisharp-vscode/wiki/Attaching-to-remote-processes

The vsdbg has an install command line, but it requires `unzip` command which s2i-dotnetcore image doesn't have.
```
$ curl -sSL https://aka.ms/getvsdbgsh | bash /dev/stdin -v latest -l ~/vsdbg
```

So I download and unzip the binary on my laptop and transfer them to the pod.

```
$ wget  https://vsdebugger.azureedge.net/vsdbg-15-1-10310-1/vsdbg-rhel.7.2-x64.zip
$ unzip vsdbg-rhel.7.2-x64.zip -d vsdbg
$ oc rsync ./vsdbg $POD_NAME:/opt/app-root/src/
$ oc exec $POD_NAME --  chmod +x /opt/app-root/src/vsdbg/vsdbg
```
Then retrieve the PID of dotnet process. In the below case, PID is `86`.
```
$ oc exec $POD_NAME -- ps aux 
USER        PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
default       1  0.3  0.2 3046960 37700 ?       SLsl Apr30   2:25 dotnet run -f netcoreapp1.1
default      86  0.0  0.8 21465492 143048 ?     SLl  Apr30   0:07 /opt/rh/rh-dotnetcore11/root/usr/lib64/dotnetcore/dotnet exec --additionalprobingpath /opt/app-root/.nuget/packages /opt/app-root/src/bin/Debug/netcoreapp1.1/src.dll
default     367  0.0  0.0  49012  1688 ?        Rs   02:25   0:00 ps aux
```

Now the pod is prepared to debug. Open the synced directory with Visual Studio code.
```
$ code src
```

Edit `launch.json` like below:
```json
{
   "version": "0.2.0",
   "configurations": [
        {
            "name": ".NET Core Docker Remote Attach",
            "type": "coreclr",
            "request": "attach",
            "processId": "86", //retrieved PID
            "pipeTransport": {
                "pipeProgram": "oc",
                "pipeArgs": [ "exec", "-it", "dotnetcoredemo-1-xxxxx", "--"], //specified the POD name
                "quoteArgs":false,
                "debuggerPath": "/opt/app-root/src/vsdbg/vsdbg",
                "pipeCwd": "${workspaceRoot}"
            },
            "sourceFileMap": {
                "/opt/app-root/src": "${workspaceRoot}"
            }
        }
    ]
}
```

Now you can start remote debugging, with F5 or debug menu on Visual Studio code.
