build command are from github actions 

unix:
```
time
```

powershell:
```
$env:java_home=""
Measure-Command { ./gradlew assembleRelease | Out-Default }
```
---

SHA: ~ 258c03512de4cb90ea3c5c752fd851d48ce47734

| target OS | builder | time |
|-|-|-|
|iOS release|2019 MBP (6C12T 9750H)||
||2018 Mini (6C12T 8700B)||
||ghactions (3C3T M1)|[14:25](https://github.com/lovegaoshi/azusa-player-mobile/actions/runs/18148373234/job/51654350672)|
||ghactions (3C3T M1)|[22:21](https://github.com/lovegaoshi/azusa-player-mobile/actions/runs/18167538062/job/51713636092)|
||ghactions (3C3T M1)|[20:44](https://github.com/lovegaoshi/azusa-player-mobile/actions/runs/18175773003/job/51741231058)|
||2023 MBA (8C8T M3)||
||||
|android release|2023 MBA (8C8T M3)||
||Linux (8C16T 3700X)||
||Windows (6C12T 5600X)||
||Linux ghactions (4C4T x86)||
||Linux ghactions (4C4T x86)||
||Linux ghactions (4C4T x86)||
||Linux ghactions (4C4T ARM)||
||Linux ghactions (4C4T ARM)||
||Linux ghactions (4C4T ARM)||

github actions M1 runner has quite a variance, but 14m is quite amazing considering android gh actions takes 40m+.

GH Windows wont resolve a corepack/global yarn error.

GH M1 runner no longer has Android sdks.

---

SHA: ~ 8ad3c01bebbd38c4daa04fba0c7fb6b0a6dc19b8

| target OS | builder | time |
|-|-|-|
|iOS release| ghactions (3C3T Apple M1) | 14:02|
|| 2019MBP (6T12T 9750H) | 22:16|
|| 2018 Mini (6C12T 8700B) | 14:59|
|| 2018 Mini (6C6T 8500B) | 
|| 2014 Mini (2C4T 4260U) |DNF|
|android release (old)| ghactions (4C4T ubuntu) | 18:51|
| | ghactions (4C4T windows)
| | ghactions (3C3T Apple M1)| 36:29|
| | 2019MBP (6T12T 9750H)
| | Ubuntu (8C16T 3700X) | 09:33|
| | WinPC (6C12T 10750H)
| | WinPC (6C12T 5600X)| 07:51?|
|android release (new)| ghactions (4C4T ubuntu) | 34:44|
| | ghactions (4C4T windows)
| | ghactions (3C3T Apple M1)| 39:27|
| | 2019MBP (6T12T 9750H)
| | Ubuntu (8C16T 3700X) | 10:44|
| | WinPC (6C12T 10750H)
| | WinPC (6C12T 5600X)| 12:00|

---

SHA: 

| target OS | builder | time |
|-|-|-|
|iOS release|2019 MBP (6C12T 9750H)||
||2018 Mini (6C12T 8700B)||
||GH runner (3C3T M1)||
||2023 MBA (8C8T M3)||
||||
|android release|2023 MBA (8C8T M3)||
||Linux (8C16T 3700X)||
||Windows (6C12T 5600X)||
||Linux GH Runner (4C4T)||

---