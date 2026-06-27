This seems bad I did try changing the quantum to lower values but it made no difference to this latency


> alsa-midi-latency-test 0.0.6
> running on Linux release 7.0.13+deb14-amd64 (version #1 SMP PREEMPT_DYNAMIC Debian 7.0.13-1 (2026-06-19)) on x86_64
> clock resolution: 0.000000001 s

> sampling 2500 midi latency values - please wait …
> press Ctrl+C to abort test

sample; latency_ms; latency_ms_worst
     0;     32.310;     32.310     
     1;     32.618;     32.618     
     4;     32.732;     32.732     
    30;     32.746;     32.746     
    34;     32.753;     32.753     
    86;     32.755;     32.755     
   265;     32.885;     32.885     
   273;     33.121;     33.121     
  1810;     33.122;     33.122     
  1858;     33.129;     33.129     
  2422;     33.134;     33.134     
  2499;     32.244;     33.134     
> done.

> latency distribution:
...
 32.1 - 32.2 ms:      141 #########
 32.2 - 32.3 ms:      264 ################
 32.3 - 32.4 ms:      137 ########
 32.4 - 32.5 ms:      814 ##################################################
 32.5 - 32.6 ms:      708 ###########################################
 32.6 - 32.7 ms:      295 ##################
 32.7 - 32.8 ms:       49 ###
 32.8 - 32.9 ms:       68 ####
 32.9 - 33.0 ms:       18 #
 33.0 - 33.1 ms:        2 #
 33.1 - 33.2 ms:        4 #

> FAIL

 best latency was 32.11 ms
 worst latency was 33.13 ms, which is too much. Please check:

  - if your hardware uses shared IRQs - `watch -n 1 cat /proc/interrupts`
    while running this test to see, which IRQs the OS is using for your midi hardware,

  - if you're running this test on a realtime OS - `uname -a` should contain '-rt',

  - your OS' scheduling priorities - `chrt -p [pidof process name|IRQ-?]`.

 Have a look at
  https://www.linuxaudio.org/resources.html
 to find out, howto fix issues with high midi latencies.
