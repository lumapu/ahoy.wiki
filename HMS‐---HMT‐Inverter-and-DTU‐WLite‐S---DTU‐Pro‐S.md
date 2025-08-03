## HMS- / HMT-Inverter and DTU-WLite-S / DTU-Pro-S Details

Links to Whitepapers, FCC IDs and HMS-101 Module Details

Closeup Photos of the disassembled DTU-WLite-S / DTU-Pro-S and HMS-101 Modules without protective metal sheet

Links to several GitHub issues which have so far documented the details


***

1. [CMT2300A RX/TX-Module](https://github.com/lumapu/ahoy/wiki/RF-Module-CMT2300A---E49-900M20S)


## What is the current process flow (communication between ARM-Chip and CMT2300A)?

After switching on the DTU, the initialization phase starts. This is where configurations in memory are retrieved and sub-areas in the DTU are configured with this information.
A CMT2300A chip is installed in the transmitter and receiver unit. This chip takes on various tasks and has its task in receiving data from the inverter and forwarding it to the ARM chip. Just as well to send data to the inverter, for example to carry out a limitation.

## Hardware
### Hoymiles DTU-WLite-S
How to disassemble the DTU?

![00_disassembly](https://github.com/user-attachments/assets/ab0de435-2191-4589-823b-cd979fea6db2)

PCB / front

![10_front_original](https://github.com/user-attachments/assets/8b074edc-ceda-4098-a869-91fda08292d7)
![11_front_original](https://github.com/user-attachments/assets/92deb2db-b1ad-4556-a0da-ac554ef28692)

PCB / backside

![20_rear_original](https://github.com/user-attachments/assets/0e7500d1-6135-47c8-b5f2-b764839ebc0a)
![21_rear_original](https://github.com/user-attachments/assets/42288bff-c6e8-4f9f-881d-ac7e89a2391c)
![22_rear_original](https://github.com/user-attachments/assets/96cd2962-31ac-4dfd-82c5-36402f701382)

Modifications for logging

![30_front_mod](https://github.com/user-attachments/assets/64cbddb5-dbce-491d-ad83-dd5f1e06df70)
![31_front_mod](https://github.com/user-attachments/assets/eef25186-40d8-42b1-a0dd-a3087bcebef0)
![32_front_mod](https://github.com/user-attachments/assets/d8477817-c2d1-4cfb-a5d6-e29c543b4e62)

### Hoymiles DTU-Pro-S
PCB / front

![10_front](https://github.com/user-attachments/assets/746844a8-c2a9-4294-98ac-2570ed55cada)

PCB / backside

![20_rear](https://github.com/user-attachments/assets/2355906e-6583-49dc-91f9-d5b5a6f97bd0)
![21_rear_detail](https://github.com/user-attachments/assets/195a1ede-57af-46b3-b1b4-de92a7781151)

Modifications for logging

![30_mod_rear](https://github.com/user-attachments/assets/d6135f78-0584-4fca-a9a0-d893c9d1258e)
![31_mod_front](https://github.com/user-attachments/assets/f70f70fc-ce5d-443d-910f-e78668531879)
![32_mod_converter](https://github.com/user-attachments/assets/5a5d1f1c-7618-40aa-b4cd-ded8f4ae236a)

Sources
- https://discord.com/channels/984173303147155506/993500210271629393/1042032120983466024
- https://github.com/tbnobody/OpenDTU/issues/1650#issuecomment-1900330064