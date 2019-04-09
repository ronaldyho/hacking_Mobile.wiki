https://github.com/ronaldyho/hacking_android/blob/master/Dark%20Arts%20aganist%20Android%20Apps.md
***

# 0. Training 
Analysing the JVM & thread dumps, http://javaeesupportpatterns.blogspot.com/2011/11/how-to-analyze-thread-dump-part-1.html  
Part 1 : https://www.youtube.com/watch?v=1qzHSEjU8Hc

# 1. Understanding the different terms 
Heap Dump and Thread Dump explanation, ORACLE, _https://middlewarebyashok.wordpress.com/2016/03/19/heap-dump-and-threaddump-and-core-dump-explanations/_

# 2. Aids to capture the dump file 

1 ADB   
Trigger dump from commandline, https://stackoverflow.com/questions/25795458/is-it-possible-to-trigger-an-android-heap-dump-from-the-command-line   
[Also] Heap Dump (Android), 4 Jun 2018, https://blog.heaphero.io/2018/06/04/how-to-capture-heap-dump-from-android-app-3-options/

_Following method works on debug apps_   
```
$ adb shell am dumpheap <PID> <HEAP-DUMP-FILE-PATH>  
  PID: Your Android App Process Id
  HEAP-DUMP-FILE-PATH: Location where heap dump file should be generated

Example:   
$ adb shell am dumpheap 1769 /data/local/tmp/android.hprof
```

2 Memory Forensics tool    
https://github.com/MobileForensicsResearch/mem 

3 Monitor tool with Android SDK     
WINDOWS ...    
MACOS /Users/admin/Library/Android/sdk/tools/Monitor    
https://securingtomorrow.mcafee.com/business/pen-testing-android-apps-part-5-analyzing-heap-dump/   

# 3. Reading the dump file 
Converting the dump file :   
https://android-developers.googleblog.com/2011/03/memory-analysis-for-android.html

```
...first you'll need to convert the .hprof file from the Dalvik format to the J2SE HPROF format. You can do this using the hprof-conv tool provided in the Android SDK. For example:

$ hprof-conv dump.hprof converted-dump.hprof
```

Next, we can read the converted file using Eclipse MAT 
- http://www.eclipse.org/mat/

-OR-

In our case, we can simply use the strings command:    
https://sensepost.com/blog/2013/poking-around-in-android-memory/
```
$ strings sample.hprof > sample_hprof_strings.txt
```

----

# Resources:   
Heap Hero, http://heaphero.io/


