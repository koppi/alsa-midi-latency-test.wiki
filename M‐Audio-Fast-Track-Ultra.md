Linux edentata 7.0.13+deb14-rt-amd64 #1 SMP PREEMPT_RT Debian 7.0.13-1 (2026-06-19) x86_64 GNU/Linux

alsa-midi-latency-test -i 28:0 -o 28:0
> alsa-midi-latency-test 0.0.6
> running on Linux release 7.0.13+deb14-rt-amd64 (version #1 SMP PREEMPT_RT Debian 7.0.13-1 (2026-06-19)) on x86_64
> clock resolution: 0.000000001 s

> sampling 10000 midi latency values - please wait …
> press Ctrl+C to abort test

sample; latency_ms; latency_ms_worst
     0;      1.230;      1.230     
     9;      1.245;      1.245     
    12;      1.251;      1.251     
    16;      1.252;      1.252     
    48;      1.580;      1.580     
    89;      1.705;      1.705     
   102;      2.091;      2.091     
   238;      2.202;      2.202     
  2325;      2.213;      2.213     
  9999;      1.124;      2.213     
> done.

> latency distribution:
...
  1.1 -  1.2 ms:     7842 ##################################################
  1.2 -  1.3 ms:     1270 ########
  1.3 -  1.4 ms:      809 #####
  1.4 -  1.5 ms:        5 #
  1.5 -  1.6 ms:        7 #
  1.6 -  1.7 ms:       11 #
  1.7 -  1.8 ms:       12 #
  1.8 -  1.9 ms:       14 #
...
  2.0 -  2.1 ms:       12 #
  2.1 -  2.2 ms:       14 #
  2.2 -  2.3 ms:        4 #

> SUCCESS

 best   latency was 1.1 ms
 mean   latency was 1.2 ms
 median latency was 1.1 ms
 worst  latency was 2.2 ms, which is great.

