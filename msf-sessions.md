# MSF Sessions

MSFconsole can manage multiple modules at the same time. This is done with the use of `Sessions`, which creates dedicated control interfaces for all of your deployed modules.

While running any available exploits or auxiliary modules in msfconsole, we can background the session as long as they form a channel of communication with the target host. This can be done either by pressing the `[CTRL] + [Z]` key combination or by typing the `background` command in the case of Meterpreter stages.

We can use the `sessions` command to view our currently active sessions.

```
msf6> sessions
```

You can use the `sessions -i [no.]` command to open up a specific session.

```
msf6> sessions -i 1
```

We would need to use the `jobs` command to look at the currently active tasks running in the background and terminate the old ones to free up the port.

```
msf6> jobs -h
msf6> jobs -l
```

To list all running jobs, we can use the `jobs -l` command. To kill a specific job, look at the index no. of the job and use the `kill [index no.]` command. Use the `jobs -K` command to kill all running jobs.

## Meterpreter

The `Meterpreter` Payload is a specific type of multi-faceted, extensible Payload that uses `DLL injection` to ensure the connection to the victim host is stable and difficult to detect using simple checks and can be configured to be persistent across reboots or system changes

Furthermore, Meterpreter resides entirely in the memory of the remote host and leaves no traces on the hard drive, making it difficult to detect with conventional forensic techniques

To run Meterpreter, we only need to select any version of it from the `show payloads` output, taking into consideration the type of connection and OS we are attacking.

The main idea we need to get about Meterpreter is that it is just as good as getting a direct shell on the target OS but with more functionality. The developers of Meterpreter set clear design goals for the project to skyrocket in usability in the future. Meterpreter needs to be:

* Stealthy
* Powerful
* Extensible

