Before going into the details for the servers, let's talk about wecutil.exe, the windows event subscription management utility. The most useful toggles i found are:

* es - lists the subscriptions on the server
* cs - creates a subscription based on the XML file you give it
* ds - deletes the subscription (but not the logs associated with it)
* gs - lists the details for the subscription
* gr - lists the running statistics for the subscription
es and gs (redacted):

**gr** will tell you when the computers last checked in

In order to modify the subscription, we need to delete and recreate - but we won't go into that now.

Lastly, let's look at some additional general knowledge.

Sometimes you might fear something is not running right, you can also use the **Get-WinEvent** cmdlet to check out what is in the forwarded events.
```
[azurebox1]: PS C:\Users\secadmin\Documents> Get-WinEvent -LogName forwardedevents -MaxEvents 10

ProviderName: Microsoft-Windows-Security-Auditing

TimeCreated Id LevelDisplayName Message
----------- -- ---------------- -------
4/20/2018 3:41:07 PM 4658 Information The handle to an object was closed....
4/20/2018 3:41:07 PM 4690 Information An attempt was made to duplicate a handle to an object....
4/20/2018 3:41:05 PM 5158 Information The Windows Filtering Platform has permitted a bind to a local port....
4/20/2018 3:41:04 PM 4658 Information The handle to an object was closed....
4/20/2018 3:41:04 PM 4658 Information The handle to an object was closed....
4/20/2018 3:41:04 PM 4658 Information The handle to an object was closed....


ProviderName: Microsoft-Windows-WinRM

TimeCreated Id LevelDisplayName Message
----------- -- ---------------- -------
4/20/2018 3:41:04 PM 132 Information WSMan operation EventDelivery completed successfully
4/20/2018 3:41:04 PM 254 Information Activity Transfer


ProviderName: Microsoft-Windows-Security-Auditing

TimeCreated Id LevelDisplayName Message
----------- -- ---------------- -------
4/20/2018 3:41:04 PM 4634 Information An account was logged off....
4/20/2018 3:41:04 PM 4624 Information An account was successfully logged on....
```
Another useful utility is **wevtutil.exe**. You can use it to check out both the permissions and the details for the different files.
```
[azurebox1]: PS C:\Users\secadmin\Documents> wevtutil.exe gl forwardedevents
name: forwardedevents
enabled: true
type: Operational
owningPublisher: Microsoft-Windows-EventCollector
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0x2;;;S-1-15-2-1)(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x7;;;SO)(A;;0x3;;;IU)(A;;0x3;;;SU)(A;;0x3;;;S-1-5-3)(A;;0x3;;;S-1-5-33)(A;;0x1;;;S-1-5-32-573)
logging:
logFileName: %SystemRoot%\System32\Winevt\Logs\forwardedevents.evtx
retention: false
autoBackup: false
maxSize: 42949672960
publishing:
fileMax: 1


[azurebox1]: PS C:\Users\secadmin\Documents> wevtutil.exe gli forwardedevents
creationTime: 2018-03-20T14:36:53.210Z
lastAccessTime: 2018-04-10T17:13:40.844Z
lastWriteTime: 2018-04-20T20:46:22.886Z
fileSize: 42949677056
attributes: 32
numberOfLogRecords: 11439257
oldestRecordNumber: 890548010
```
Check out the lastWriteTime - if you fear stuff isn't working, the last write time in UTC will show you when the sources last sent logs.

Lastly, you can use the wevtutil.exe utility to change the size of the log files:
```
[azurebox1]: PS C:\Users\secadmin\Documents> wevtutil.exe sl ForwardedEvents /ms:42949672960
```