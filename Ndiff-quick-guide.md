## ndiff quick guide

Ndiff compares two XML outputs and prints differences. Human readable and XML format. ndiff tasks are typically sheduled by CRON on UNIX systems. Also used by Zenmap GUI.

```
ndiff <options> <file1.xml> <file2.xml>
```

-h : help
-v : verbose
--text : human output
--xml : xml output

Changes in output are marked with + or -, like git diff. Verbose shows what did not change as well.

### XML output

Information is enclosed inside nmapdiff, scandiff, hostdiff and portdiff markups.

Periodic ndiff can be ran like following : https://nmap.org/book/ndiff-man-periodic.html

Exit code of ndiff is 0 if scans are the same, 1 if different, 2 if error occurs.