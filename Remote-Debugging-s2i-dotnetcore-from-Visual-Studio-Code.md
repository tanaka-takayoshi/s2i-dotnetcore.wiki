Note: Now updating for .NET Core 2.0

At first sync the source code between a pod and your local directory.

```
$ export POD_NAME=dotnetcoredemo-1-xxxxx
$ oc rsync $POD_NAME:/opt/app-root/app ./
```

Then install vsdbg. The vsdbg is renamed from clrdbg.

- https://github.com/OmniSharp/omnisharp-vscode/releases/tag/v1.8.0
- https://github.com/OmniSharp/omnisharp-vscode/wiki/Attaching-to-remote-processes

The vsdbg has an install command line, but it requires `unzip` command which s2i-dotnetcore image doesn't have.
```
$  $ oc rsh $POD_NAME 
sh-4.2$ curl -sSL https://aka.ms/getvsdbgsh | bash /dev/stdin -v latest -l ~/vsdbg
Info: Creating install directory
Using arguments
    Version                    : 'latest'
    Location                   : '/opt/app-root/vsdbg'
    SkipDownloads              : 'false'
    LaunchVsDbgAfter           : 'false'
    RemoveExistingOnUpgrade    : 'false'
Info: Using vsdbg version '15.1.10630.1'
Info: Previous installation at /opt/app-root/vsdbg not found
Info: Using Runtime ID 'linux-x64'
Downloading https://vsdebugger.azureedge.net/vsdbg-15-1-10630-1/vsdbg-linux-x64.zip
unzip command not found. Install unzip for this script to work.
```

So I download and unzip the binary on my laptop and transfer them to the pod.

```
$ curl -sSL https://aka.ms/getvsdbgsh | bash /dev/stdin -v latest -l ./vsdbg -r linux-x64
$ oc rsync ./vsdbg $POD_NAME:/opt/app-root/app/
```

Then retrieve the PID of dotnet process. In the below case, PID is `1`.

```
$ oc exec $POD_NAME -- ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
1000070+     1  0.8  2.4 11898676 95664 ?      SLsl 16:16   0:08 dotnet app.dll
1000070+   617  0.0  0.0  49024  1696 ?        Rs   16:33   0:00 ps aux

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
            "processId": "1",
            "pipeTransport": {
                "pipeProgram": "oc", 
                "pipeArgs": [ "exec", "-it", "<POD_NAME>", "--"], 
                "quoteArgs":false, 
                "debuggerPath": "/opt/app-root/app/vsdbg/vsdbg", 
                "pipeCwd": "${workspaceRoot}"
            },
            "justMyCode":false,
            "sourceFileMap": { "/opt/app-root/src/app": "${workspaceRoot}"}
        }
    ]
}
```

The key of ``sourceFileMap`` should be the build directory. "/opt/app-root/src/app" is for the value for runtime image.

Now you can start remote debugging, with F5 or debug menu on Visual Studio code.
