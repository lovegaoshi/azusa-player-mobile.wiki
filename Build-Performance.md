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

====================================================================================================================================

repo used around https://github.com/lovegaoshi/azusa-player-mobile/tree/8ad3c01bebbd38c4daa04fba0c7fb6b0a6dc19b8
build command are from github actions 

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

unix:
```
time
```

powershell:
```
$env:java_home=""
Measure-Command { ./gradlew assembleRelease | Out-Default }
```