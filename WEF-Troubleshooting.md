Every once in a while WEF will just get stupid and die. The service will be running, but not really working. Luckily it logs its incompetence as event 1000.

So, to try to at least detect the failure, we have a watcher set up to send alerts if it finds any of these events in the last 4 hours.

Once we get the alert, go to the problem server and retry the subscription with:

`wecutil.exe rs [subscription_name_here]`

You may find that retrying the subscription either takes a very long time to restart the subscription, or it may never restart. In this situation, it may be best to restart the Windows Event Collector service or simply reboot the collector altogether.