This is a TODO List for LTP development. The purpose of this page is to keep a list of what should be fixed/cleaned up, etc.

If you aren't familiar with LTP development and would like to give a helping hand feel free to ask on LTP mailing list at ltp-list@lists.sourceforge.net.

There is also coverity report for LTP, the current one was send to Mailing List in [this mail](http://sourceforge.net/mailarchive/message.php?msg_id=31482867).

| Test(s) location | What needs to be done | Status |
|---|---|---|
| testcases/kernel/ipc/ipc_stress/*.c  | Cleanup & port to LTP API ||
| pthread_create/1-6.c | Occasionally fails on machines with >= 5 CPUs, needs to be rewritten ||
| testcases/kernel/syscalls/fcntl/fcntl16.c | The test uses tst_resm(TINFO, "Test PASSED") instead of tst_resm(TPASS, "Testing xyz"), needs review ||