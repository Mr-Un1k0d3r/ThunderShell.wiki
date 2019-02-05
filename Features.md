
## Integrated Unmanaged PowerShell
The client is using a C# unmanaged approach to execute PowerShell code. This allows the user to execute arbitrary PowerShell commands directly on the shell, without invoking `powershell.exe`

## Network traffic formatting
(Under development) ThunderShell allows you to configure the network request performed by the client by setting arbitrary headers and changing the format of the data sent to the server.

Default profile configuration file `profile.json`:
```
{
        "headers": {
                                "X-Powered-By": "ASP.NET",
                                "X-AspNet-Version": "4.0.30319",
                                "Set-Cookie": "ASP.NET_SessionId={{random}}[32];"
                },

        "autocommands": ["ipconfig", "route -nr", "netstat -ano", "screenshot"],
        "auto-interact": "on"
}
```
The `{{random}}[size]` syntax can be used to set arbitrary values at runtime.

## Advantage Against Detection
The "core" RAT doesn't require a second stage to be injected / loaded in memory.

## Integrated Key-logger
The RAT contain a integrated key-logger that store all input in memory and send the data directly to our C2 server.

## Screenshot Capability
The screenshot feature support multi-screen layout and do not create any file on a victim machine.

## Logging Capabilities
The tool provides typical web traffic and error logs. Chat and commands for every active session are saved on disk for future reference. The log folder structure contains each shell output, key-logger feeds and screenshots sorted by date.

## Multi Users Interface
ThunderShell can be used through the CLI and the web interface and supports several users at the same time on both the web interface and the CLI.

## Multithreading
ThunderShell client supports threading, meaning you can execute several commands in parallel on your target. 

## Malleable Configuration
The tool let you easily configure the headers information to mimic any web server you wish. 

- Splash Page Configuration

  You can customize the "error" page that is returned for each GET request by specifying your HTML template through the 
  `http-default-404` variable. The file needs to be placed in the `html` folder and dependencies (such as images) in the 
  `download` folder. By default ThunderShell mimics an IIS server and returns the default IIS server page.

- Delivering Arbitrary Files
  
  Everything that is placed in the `download` folder can be downloaded from the web server. For example, 
  `/root/ThunderShell/download/evil.exe` can be is available at: `http://1.1.1.1:13337/evil.exe`