Example
-

```
tracert qq.com

#output:

Tracing route to qq.com [203.205.254.157]
over a maximum of 30 hops:

  1     6 ms     8 ms     7 ms  192.168.3.250
  2     1 ms    <1 ms    <1 ms  192.168.9.254
  3     1 ms    <1 ms    <1 ms  112-0-0-10.champlain.edu [10.0.0.112]
  4     1 ms     1 ms    <1 ms  10.0.2.2
  5     1 ms     1 ms     1 ms  132.198.255.246
  6     8 ms     8 ms     6 ms  tge-0-0-0-30-0.1082.core1.alba.net.internet2.edu [198.71.47.169]
  7    66 ms    67 ms    67 ms  fourhundredge-0-0-0-2.4079.core2.clev.net.internet2.edu [163.253.1.21]
  8    66 ms    65 ms    65 ms  fourhundredge-0-0-0-23.4079.core1.clev.net.internet2.edu [163.253.2.146]
  9    66 ms    67 ms    64 ms  fourhundredge-0-0-0-2.4079.core1.eqch.net.internet2.edu [163.253.1.211]
 10    67 ms    67 ms    67 ms  fourhundredge-0-0-0-1.4079.core1.chic.net.internet2.edu [163.253.1.206]
 11    66 ms    67 ms    67 ms  fourhundredge-0-0-0-1.4079.core2.kans.net.internet2.edu [163.253.2.29]
 12    66 ms    66 ms    67 ms  fourhundredge-0-0-0-1.4079.core2.denv.net.internet2.edu [163.253.1.250]
 13    67 ms    65 ms    67 ms  fourhundredge-0-0-0-3.4079.core2.salt.net.internet2.edu [163.253.1.169]
 14    68 ms    66 ms    66 ms  fourhundredge-0-0-0-8.4079.core1.losa.net.internet2.edu [163.253.1.114]
 15    66 ms    66 ms    66 ms  fourhundredge-0-0-0-48.4079.agg1.losa2.net.internet2.edu [163.253.1.197]
 16     *        *        *     Request timed out.
 17   226 ms   224 ms   224 ms  HundredGE0-0-0-1.br06.hkg05.pccwbtn.net [63.223.31.218]
 18   223 ms   227 ms   226 ms  63-218-56-142.static.pccwglobal.net [63.218.56.142]
 19     *        *        *     Request timed out.
 20     *        *        *     Request timed out.
 21     *        *        *     Request timed out.
 22     *        *        *     Request timed out.
 23   227 ms   223 ms   225 ms  203.205.254.157

Trace complete.

```

- requests were timed out because the traced network is too far away (given that it's located in China - if I were to trace a domain in the US it would take less than 10 router hops)