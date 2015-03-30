This wiki has very basic troubleshooting tips when things go wrong.

First thing: all classes that parses tabular data (data that looks like a table, in other words, almost **all of them** from `srvrmgr`) will expected to find a specific format in the table header: that means the fields names and order of appearance.

In most cases also, the `srvrmgr` program will generate the output of a command showing the columns/fields in a different order or with truncated names. You **want** to fix that before running even a proof of concept available in the examples directory of the API.

How you do that? Configure the srvrmgr about how you want the output to be. Use the Pod of each parsing class to check what is expected. Then be sure to `save preferences` because you will want to load that configuration latter.

Pay attention also to the fact of using a field delimiter. In most cases, using a delimiter is more reliable then using fixed length to parse the output of a command. Specially if you have data coming from different servers with different set of components.

Are you using a field delimiter? Then make sure to configure the Siebel::Srvrmgr::Daemon appropriately.

Unfortunately IPC might not be as reliable as we would like to. `srvrmgr` buffers output, so even in UNIX-like operational systems something might go wrong. That said, unless you need:

* To connect just once to the Siebel Enterprise and remain connect until the end of whatever your doing.
* Execute a lot of commands in a sequence or with some interval between each execution.
* To decide during running time which command you want to execute.

Stick to the Siebel::Srvrmgr::Daemon::Light subclass since it will not use IPC at all. Simple things are easy to fix.

After you did all that, if you still had an error, turn the debugging on. Check Siebel::Srvrmgr Pod for that.