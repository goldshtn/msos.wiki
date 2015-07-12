### Introduction

This tutorial guides you through msos's main functionality and useful commands. The support files for this tutorial are located [here](http://example.com). These are dump files that you will analyze and inspect using msos.

> Note that this tutorial is not a complete reference -- refer to the [Home](Home) page for the entire suite of msos commands.

### Opening a Crash Dump

In this section, you will open a crash dump of a .NET application and inspect the reason for the crash. Open a command prompt and navigate to the folder where you put the 32-bit version of msos.exe. Begin by configuring the _NT_SYMBOL_PATH environment variable to point to the Microsoft symbol server (symbols are explained later):

```
set _NT_SYMBOL_PATH=srv*C:\Symbols*http://msdl.microsoft.com/download/symbols
```

Run the following command to open msos with the first dump file (specify the full path to crash.dmp as necessary):

```
msos -z crash.dmp
```

msos should be able to determine which thread has experienced a crash and switch to that thread. The output should resemble the following:

```
C:\Temp\msos_x86>msos -z crash.dmp
Opened dump file 'C:\temp\dumps\FileExplorer.exe.736.dmp', architecture X86, 1 CLR versions detected.
#0 Flavor: Desktop, Version: v4.0.30319.34014
Symbol path: srv*c:\Symbols*http://msdl.microsoft.com/download/symbols
Using Data Access DLL at: C:\Windows\Microsoft.NET\Framework\v4.0.30319\mscordacwks.dll
3>
```

The `3>` prompt means you are currently in the context of the managed thread #3. If there is a current exception on that thread, you can see it by running the `!pe` command. Go ahead and do it -- the output should resemble the following:

```
3> !pe
Exception object: 00000000063e9118
Exception type:   System.NullReferenceException
Message:          Object reference not set to an instance of an object.
Inner exception:  <none>
HResult:          80004003
Stack trace:
SP                   IP                   Function
Cannot find symbol file http://msdl.microsoft.com/download/symbols/FileExplorer.pdb/fb1840b4b3084de4a3ce40e6287a7df11/FileExplorer.pdb
Cannot find symbol file http://msdl.microsoft.com/download/symbols/FileExplorer.pdb/fb1840b4b3084de4a3ce40e6287a7df11/FileExplorer.pd_
Cannot find symbol file http://msdl.microsoft.com/download/symbols/FileExplorer.pdb/fb1840b4b3084de4a3ce40e6287a7df11/file.ptr
000000000517F614     0000000000740A6A     FileExplorer.MainForm+<>c__DisplayClass1.<treeView1_AfterSelect>b__0(System.Object)
000000000517F650     0000000073258F01     System.Threading.QueueUserWorkItemCallback.WaitCallback_Context(System.Object)
000000000517F658     000000007323DF16     System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext, System.Threading.ContextCallback, System.Object, Boolean)
000000000517F6C4     000000007323DE65     System.Threading.ExecutionContext.Run(System.Threading.ExecutionContext, System.Threading.ContextCallback, System.Object, Boolean)
000000000517F6D8     000000007329914F     System.Threading.QueueUserWorkItemCallback.System.Threading.IThreadPoolWorkItem.ExecuteWorkItem()
000000000517F6EC     0000000073298949     System.Threading.ThreadPoolWorkQueue.Dispatch()
000000000517F73C     0000000073298834     System.Threading._ThreadPoolWaitCallback.PerformWaitCallback()
```

Note the warning messages displayed about missing symbols -- the FileExplorer.pdb file. Debugging symbols are required to display source-level information (source file name and line number). Exit msos by typing `q`. Back on the command prompt, append the path to FileExplorer.pdb (it's alongside crash.dmp) to the symbol path environment variable:

```
set _NT_SYMBOL_PATH=%_NT_SYMBOL_PATH%;C:\Path\To\FileExplorer
```

Now run msos again, and ask for thread #3's call stack. This time, you should see more detailed information that includes line numbers:

```
TODO
```

In some cases, this information might be sufficient to diagnose the crash. In other cases, you might need to determine what other threads were doing at the time of the crash. Key in the `!Threads` command to see a list of the application's threads.

It looks like thread number TODO is the only other managed thread in this application. Switch to the thread by using the `~ TODO` command. Now, display that thread's call stack by using the `!CLRStack` command. The output should resemble the following:

```
TODO
```

It seems that this thread is waiting for console input; it's not related to our crash.

### Heap Analysis

In this section, you will experiment with an application that leaks memory. You will use msos to determine which objects are not being reclaimed, and figure out what is holding them in memory.

> TODO

### Heap Queries

In this section, you will analyze a dump of a working ASP.NET application. You will use msos to determine which HTTP requests are currently in flight, and inspect custom application objects.

> TODO

### Live Target

In this section, you will attach msos to a live process on your system and inspect the heap and some application objects.

> TODO