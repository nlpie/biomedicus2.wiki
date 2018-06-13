### Prerequisites

Start by making sure that you have the Java 8 prerequisite satisfied.
```bash
$ java -version
java version "1.8.0_131"
Java(TM) SE Runtime Environment (build 1.8.0_131-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.131-b11, mixed mode)
```

If you do not have java running you can find installations on installing the jdk here: https://docs.oracle.com/javase/8/docs/technotes/guides/install/linux_jdk.html

### Downloading BioMedICUS

Set the version of BioMedICUS you want to use:

```bash
$ VERSION=1.8.4
```

Download BioMedICUS from the GitHub releases page:

```bash
$ curl -LO https://github.com/nlpie/biomedicus/releases/download/v$VERSION/biomedicus-distribution-$VERSION-release.zip
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                               Dload  Upload   Total   Spent    Left  Speed
100   631    0   631    0     0   2641      0 --:--:-- --:--:-- --:--:--  2651
100 21.7M  100 21.7M    0     0  3268k      0  0:00:06  0:00:06 --:--:-- 4704k
```

Alternatively, you can also download it to another computer and then transfer using rsync:

```bash
$ rsync -av biomedicus-distribution-$VERSION-release.zip destination-hostname:~/
building file list ... done
biomedicus-distribution-$VERSION-release.zip
Killed by signal 1.

sent 22770367 bytes  received 42 bytes  6505831.14 bytes/sec
total size is 22767430  speedup is 1.00
```

Next download the biomedicus data from GitHub using the same method as above
```
$ curl -LO https://github.com/nlpie/biomedicus/releases/download/v$VERSION/biomedicus-data-$VERSION-umls.zip
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                   Dload  Upload   Total   Spent    Left  Speed
100   620    0   620    0     0   2471      0 --:--:-- --:--:-- --:--:--  2480
100  640M  100  640M    0     0  5852k      0  0:01:52  0:01:52 --:--:-- 8570k
```
As above the "rsync" method will also work here. You will need to use the rsync method if you want to use the more comprehensive SNOMED_CT models.

### Installing

Create a biomedicus directory: 
```  
$ mkdir biomedicus
```
Unzip the biomedicus binaries:
```
$ cd biomedicus
$ unzip ../biomedicus-distribution-$VERSION-release.zip
```
Create a data directory:
```
$ mkdir data
```
Unzip the data:
```
$ cd data
$ unzip ../../biomedicus-data-$VERSION-umls.zip
```
This completes installing BioMedICUS purely using a command line. From here you can continue with the [[Running BioMedICUS|Running BioMedICUS]] guide, although you will have to manually edit CPE files and use runCPE rather than the CPM, since the graphical based CPM will not work.
