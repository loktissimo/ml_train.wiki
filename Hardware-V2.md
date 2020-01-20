## Сервер обучения, вариант 2

CPU:
```
$ lscpu
Архитектура:             x86_64
CPU op-mode(s):          32-bit, 64-bit
Порядок байт:            Little Endian
CPU(s):                  48
On-line CPU(s) list:     0-47
Потоков на ядро:         1
Ядер на сокет:           48
Сокетов:                 1
NUMA node(s):            1
ID прроизводителя:       GenuineIntel
Семейство ЦПУ:           6
Модель:                  79
Имя модели:              Intel(R) Xeon(R) CPU E5-2680 v4 @ 2.40GHz
Степпинг:                1
CPU МГц:                 2399.998
BogoMIPS:                4799.99
Разработчик гипервизора: Microsoft
Тип виртуализации:       полный
L1d cache:               32K
L1i cache:               32K
L2 cache:                256K
L3 cache:                35840K
NUMA node0 CPU(s):       0-47
Флаги:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss ht syscall nx pdpe1gb rdtscp lm constant_tsc rep_good nopl xtopology cpuid pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 movbe popcnt aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch invpcid_single pti fsgsbase bmi1 hle avx2 smep bmi2 erms invpcid rtm rdseed adx smap xsaveopt
```
**MEM:**
```
$ cat /proc/meminfo
MemTotal:       65959600 kB
MemFree:         1226788 kB
MemAvailable:    2374556 kB
Buffers:          217024 kB
Cached:          1425300 kB
SwapCached:          788 kB
Active:           687356 kB
Inactive:        1083536 kB
Active(anon):     103372 kB
Inactive(anon):    25980 kB
Active(file):     583984 kB
Inactive(file):  1057556 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       1003516 kB
SwapFree:         991228 kB
Dirty:            119204 kB
Writeback:             0 kB
AnonPages:        128008 kB
Mapped:            40340 kB
Shmem:               712 kB
Slab:             395940 kB
SReclaimable:     193892 kB
SUnreclaim:       202048 kB
KernelStack:        8944 kB
PageTables:         5692 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:    33983316 kB
Committed_AS:     339128 kB
VmallocTotal:   34359738367 kB
VmallocUsed:           0 kB
VmallocChunk:          0 kB
HardwareCorrupted:     0 kB
AnonHugePages:         0 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
CmaTotal:              0 kB
CmaFree:               0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
DirectMap4k:      473024 kB
DirectMap2M:     7915520 kB
DirectMap1G:    58720256 kB
```