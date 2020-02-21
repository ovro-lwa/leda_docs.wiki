## Server hardware
### ledaovro (head node)
* Ubuntu 12.04.5 LTS (GNU/Linux 3.5.0-23-generic x86_64)
* 16 GB RAM
* 2x Intel Xeon E3-1230 V2 @ 3.30GHz

###ledaovro1-11
* Ubuntu 12.04.2 LTS (GNU/Linux 3.5.0-23-generic x86_64)
* [Supermicro 1027TR-TQF](http://www.supermicro.com/products/system/1U/1027/SYS-1027TR-TQF.cfm)
* 2x Intel(R) Xeon(R) CPU E5-2670 0 @ 2.60GHz
* 128 GB RAM
* 2x NVIDIA K20X GPU
* 1x Mellanox ConnectX-3 40GbE NIC

###ledaovro12
* Ubuntu 12.04.5 LTS (GNU/Linux 3.13.0-32-generic x86_64)
* [Supermicro 1027GR-TRF](http://www.supermicro.com/products/system/1U/1027/SYS-1027GR-TRF.cfm)
* 2x Intel(R) Xeon(R) CPU E5-2670 0 @ 2.60GHz
* 128 GB RAM
* 2x NVIDIA K40 GPU
* 1x Mellanox ConnectX-3 40GbE NIC

###ledastorage (ZFS server)
* OpenIndiana SunOS 5.11 (oi_151a7)
* Intel(R) Xeon(R) CPU E5-2643 0 @ 3.30GHz
* 128 GB RAM
* 2x Emulex OneConnect 10Gb NIC
* 64x 4TB HDDs

###europa1
* Ubuntu 12.04.2 LTS (GNU/Linux 3.5.0-23-generic x86_64)
* [Supermicro 1027TR-TQF](http://www.supermicro.com/products/system/1U/1027/SYS-1027TR-TQF.cfm)
* 128 GB RAM
* 2x Tesla M2070, 1x Tesla K10

###europa2
* Ubuntu 12.04.2 LTS (GNU/Linux 3.2.0-38-generic x86_64)
* [Supermicro 1027TR-TQF](http://www.supermicro.com/products/system/1U/1027/SYS-1027TR-TQF.cfm)
* 64 GB RAM
* 3x Tesla M2090, 1x Tesla M2070
* 1x Mellanox ConnectX-3 10GbE NIC

## Networking hardware

### Mellanox SX1024 10/40GbE switch

Main high-speed Ethernet switch; connects ROACH-2 boards via 10GbE to ledastorage1-12 via 40GbE, and europa1-2 via 10GbE. 

* 12x QSFP+ 40GbE ports
* 48x SFP+ 10GbE ports
* [Product brief](http://www.mellanox.com/page/products_dyn?product_family=130&mtag=sx1024)

### HP 2920-48G 1GbE Switch
* 48x 1GbE ports
* [product brief](http://www8.hp.com/za/en/products/networking-switches/product-detail.html?oid=5354561)

### HP 2920-24G 1GbE/10GbE Switch
* 24x 1GbE ports
* 1x [HP 2-port 10GbE SFP+ module J9731A](http://www8.hp.com/vn/en/products/oas/product-detail.html?oid=5354567)
* [product brief](http://www8.hp.com/us/en/products/networking-switches/product-detail.html?oid=5354555)

### Fiber transceivers
* [TrendNet TFC-1000MGB Mini-GBIC Fiber to CAT-6](http://www.trendnet.com/products/proddetail.asp?prod=375_TFC-1000MGA)

### ASTM: Cisco WS-C2960X-24TD-L
[Product brief](http://www.cisco.com/c/en/us/products/switches/catalyst-2960-x-series-switches/models-comparison.html)



## ROACH / FPGA Hardware

### rofl1-16
* [CASPER ROACH2 board](https://casper.berkeley.edu/wiki/ROACH2)
* [1x Xilinx SX475T FPGA](http://www.xilinx.com/products/silicon-devices/fpga/virtex-6/sxt.html)
* [2x ADC16x250-8 digitizer cards](https://casper.berkeley.edu/wiki/ADC16x250-8)
* [1x Quad SFP+ Mezzanine card](https://casper.berkeley.edu/wiki/SFP%2B)

### Clocking / PPS
* [Valon 5007 synthesizer board](http://valontechnology.com/5007%20synthesizer.html)
* [Trimble Thunderbolt E GPS disciplined clock](http://www.trimble.com/timing/thunderbolt-e.aspx?dtID=overview)
* [CASPER 16-way 1PPS splitter](https://casper.berkeley.edu/wiki/16_way_1PPS_driver)

## Power management
* [1x Raritan PX2-2496 output power strip](http://www.raritan.com/products/power-distribution/intelligent-rack-pdus)
* [2x Sentry Basic CB-12H2-l630 PDU](http://www.servertech.com/products/basic-pdus/basic-pdu-cb-12h)