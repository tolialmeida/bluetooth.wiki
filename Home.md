**Beacon** 

sudo hcitool -i hci0 cmd 0x08 0x0008 1e 02 01 1a 1a ff 59 00 02 15 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 34 12 78 56 c5 00
* 1e= total bytes
* 02 01 1a= length (02): flags (01):value (1a)
* 1a ff 59.....= length (1a): company(ff): value (00 59 (nordicsemiconductor))   
