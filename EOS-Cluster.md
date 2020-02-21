# EOS Cluster

## VLAN-8 Nodes M247  Jack 2096D2

|Node     |    Static IP       |    MAC            | CF ID No. | SAO        |          |
|:----:|:---:|:---:|:---:|:---:|:---:|
|ledadsp  |    131.142.8.142   |                   | CFA-09114 | Harvard    |          |
|eos10g   |    131.142.9.226   | B0-B9-8A-52-B6-0E | CFA-09610 | N/A        |          |
|eos40g   |    131.142.9.227   | 24:8A:07:B2:67:E4 | CFA-09612 | SAO-381824 | B267-E4  |
|eos1     |    131.142.9.222   | ac:1f:6b:05:72:ac | CFA-09606 | SAO-381823 | SM114738 |
|eos2     |    131.142.9.223   | ac:1f:6b:05:72:96 | CFA-09607 | SAO-381822 | SM114737 |
|eos3     |    131.142.9.224   | ac:1f:6b:05:72:94 | CFA-09608 | SAO-381821 | SM114739 |
|eos4     |    131.142.9.225   | ac:1f:6b:05:72:5e | CFA-09609 | SAO-381820 | SM114755 |
|ledazfs  |    131.142.8.190   |                   |           |            |          | 


### OS 
ledazfs:  SunOS 5.11 illumos-f83b46b i86pc i386 i86pc Solaris

eos# & ledadsp:  Ubuntu 16.04 LTS (GNU/Linux 4.4.0-45-generic x86_64)

### Networking
router    131.142.152.1

resolver  131.142.21.50

netmask   255.255.248

Need ifconfig data and dev. IDs.
Need DHCP assignments for 40G.
Need zfs pools online.