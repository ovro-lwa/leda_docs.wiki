*Last updated Feb 1st 2015*

## Main network

The main network, <169.254.128.*>, connects all servers, roaches, switches and IPMI together. Note that the raritan is on a separate network (129.100) with a direct connection to the head node.

Hostname        | IP Address
----------------|---------------
ledaovro1       | 169.254.128.10  
ledaovro2       | 169.254.128.11  
ledaovro3       | 169.254.128.12  
ledaovro4       | 169.254.128.13  
ledaovro5       | 169.254.128.14  
ledaovro6       | 169.254.128.15  
ledaovro7       | 169.254.128.16  
ledaovro8       | 169.254.128.17  
ledaovro9       | 169.254.128.18  
ledaovro10      | 169.254.128.19  
ledaovro11      | 169.254.128.20  
ledaovro12      | 169.254.128.21  
europa1         | 169.254.128.22   
europa2         | 169.254.128.23
ledastorage     | 169.254.128.25
ledaovro1-ipmi  | 169.254.128.30  
ledaovro2-ipmi  | 169.254.128.31  
ledaovro3-ipmi  | 169.254.128.32  
ledaovro4-ipmi  | 169.254.128.33  
ledaovro5-ipmi  | 169.254.128.34  
ledaovro6-ipmi  | 169.254.128.35  
ledaovro7-ipmi  | 169.254.128.36  
ledaovro8-ipmi  | 169.254.128.37  
ledaovro9-ipmi  | 169.254.128.38  
ledaovro10-ipmi | 169.254.128.39  
ledaovro11-ipmi | 169.254.128.40  
ledaovro12-ipmi | 169.254.128.41  
europa1-ipmi    | 169.254.128.42   
europa2-ipmi    | 169.254.128.43
ledastorage-ipmi| 169.254.128.45  
rofl1           | 169.254.128.68  
rofl2           | 169.254.128.69  
rofl3           | 169.254.128.70  
rofl4           | 169.254.128.71  
rofl5           | 169.254.128.72  
rofl6           | 169.254.128.73  
rofl7           | 169.254.128.74  
rofl8           | 169.254.128.75  
rofl9           | 169.254.128.76  
rofl10          | 169.254.128.77  
rofl11          | 169.254.128.78  
rofl12          | 169.254.128.79  
rofl13          | 169.254.128.80  
rofl14          | 169.254.128.81  
rofl15          | 169.254.128.82  
rofl16          | 169.254.128.83 
mgmt-switch     | 169.254.128.101 
hp24port        | 169.254.128.102 
mellanox        | 169.254.128.125  
raritan         | 169.254.**129**.100

## 40/10GbE Network

This network <192.168.40.*> is connected to the Mellanox SX1024 40/10GbE switch.

Hostname           | IP Address
-------------------|---------------
ledaovro1-40g      | 192.168.40.10   
ledaovro2-40g      | 192.168.40.11   
ledaovro3-40g      | 192.168.40.12   
ledaovro4-40g      | 192.168.40.13   
ledaovro5-40g      | 192.168.40.14   
ledaovro6-40g      | 192.168.40.15   
ledaovro7-40g      | 192.168.40.16   
ledaovro8-40g      | 192.168.40.17   
ledaovro9-40g      | 192.168.40.18   
ledaovro10-40g     | 192.168.40.19   
ledaovro11-40g     | 192.168.40.20   
ledaovro12-40g     | 192.168.40.21
europa1-10g        | 192.168.40.22   
europa2-10g        | 192.168.40.23 

## Storage network

This network connects all servers via 1GbE to the storage server via a 10GbE link. This is on the HP-24 port switch. *Side note: the 10GbE cable on this switch must be HP brand or it won't work!*

Hostname            | IP Address
--------------------|---------------
ledaovro1-storage   | 169.254.50.10
ledaovro2-storage   | 169.254.50.11
ledaovro3-storage   | 169.254.50.12
ledaovro4-storage   | 169.254.50.13
ledaovro5-storage   | 169.254.50.14
ledaovro6-storage   | 169.254.50.15
ledaovro7-storage   | 169.254.50.16
ledaovro8-storage   | 169.254.50.17
ledaovro9-storage   | 169.254.50.18
ledaovro10-storage  | 169.254.50.19
ledaovro11-storage  | 169.254.50.20
ledaovro12-storage  | 169.254.50.21
europa1-storage     | 169.254.50.22
europa2-storage     | 169.254.50.23
ledastorage-10g     | 169.254.50.30


## Rabbit network

A network <192.168.25.*> from the headnode to a crappy ASUS switch in the ARX rack is used for control of the ARX and SAX systems.

Hostname    | IP Address
------------|---------------
ledaovro    | 192.168.25.1
arx-rabbit1 | 192.168.25.2
arx-rabbit2 | 192.168.25.4  
arx-rabbit3 | 192.168.25.5  
arx-rabbit4 | 192.168.25.6  
sax-rabbit  | 192.168.25.7  

## All-sky transient monitor

The ASTM consists of 6 machines connected to a [Cisco WS-C2960X-24TD-L](LEDA OVRO hardware#astm-cisco-ws-c2960x-24td-l) switch. 
This switch is connected via 10 GbE to the leda storage switch. 

Our machines are using 
the following IP addresses on <169.254.50.0/24>:

* 140 - 142
* 151 - 153
* 179 - 183

The first two ranges are host IP addresses and the last range is 
IPMI/iLo. I plan to move the 140-142 range upwards to 148-150 next time 
I'm there to make the ranges contiguous. We currently need to come in 
via the leda head node. We'll set up direct external access next time.

We also have an infiniband network. We're using 192.168.0.0/24 for 
IPoIB  (this is irrelevant to the main leda network)

Hostname       | IP Address
---------------|---------------
astm-mgs       | 169.254.50.140 
astm-oss1      | 169.254.50.141 
astm-oss2      | 169.254.50.142 
astm01 astm    | 169.254.50.151 
astm02         | 169.254.50.152 
astm03         | 169.254.50.153 
astm-mgs-ipmi  | 169.254.50.178 
astm-oss1-ipmi | 169.254.50.179 
astm-oss2-ipmi | 169.254.50.180 
astm01-ilo     | 169.254.50.181 
astm02-ilo     | 169.254.50.182 
astm03-ilo     | 169.254.50.183 
