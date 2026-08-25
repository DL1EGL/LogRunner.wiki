If a single central window is not sufficient and you need to display more information and functions simultaneously – which cannot all fit on a single monitor or PC – that is what the Network Sync feature is designed for.

Via the Tools menu, the Network sync function can be used to distribute information from LogRunner across multiple windows running on the same PC or on PCs located on the same subnet. To do this, the client windows connect to the main programme – the hub. Data is exchanged in both directions. Actions performed on the client have a direct effect on the hub and vice versa.

**Waterfall display**

The only exception to this is the waterfall display, as it generates too high a volume of data. If the waterfall display is to be shown on a client window, the client must be connected directly to the transceiver via the Cat control. This also limits the number of client windows displaying the waterfall to one client.

**Example**

The example below shows the LogRunner Hub at the top centre. Below this, a client displays the bands worked for the call sign entered in the call sign field. At the top right, a client window shows the propagation conditions, and below that is the globe with the current path. In the top left-hand corner, the display captured via the Capture function from the HDMI output is also shown in a client window. In the bottom left-hand corner, you can see the band map, which is updated based on reports from the DX Cluster.

Capture function

A simple HDMI-to-USB capture card is required for the capture function. The HDMI output of the Icom IC-7300 MK2 is connected to this card. LogRunner uses ffmpeg to display this signal in the client window. 

<br>

<img width="900" height="361" alt="Logrunner_Network_sync_900_example1" src="https://github.com/user-attachments/assets/a6e46e25-5abe-4db0-a3df-4e02a3d59ed7" />

**Typical command:**

<br>

LogRunner.exe --client Bandmap --mask cluster:map

<br>

| Identifier | Displays |
| --- | --- |
| (blank) | List all new or modified files |
| cluster:table | DX cluster, table |
| cluster:map | DX cluster, band map |
| cluster:stats | DX cluster, statistics |
| cluster:logTable | Logbook table |
| cluster:map | Map |
| cluster:solar | Solar activity |
| cluster:scope | Band scope |
| cluster:workedBands | Band matrix |

**Sample**

Below is an example showing three active client connections on a desktop. All four instances (1x hub, 3x clients) are running in dark mode.

**Filters and Alarms**
<br>

Filters and alarms can be set separately for each client.

<br>

<img width="900" height="511" alt="Logrunner_Network_sync_Sample_Darkmode_Hub_and_three_clients_900" src="https://github.com/user-attachments/assets/de034bbd-8567-4bff-add7-02ba83d471dc" />

<br>

<img width="900" height="435" alt="Logrunner_Network_sync_Tools_DX_Cluster_900" src="https://github.com/user-attachments/assets/9683a674-b147-4f97-9a8c-4a3c9abf3e0b" />

<br>

**Basic data flow**

The settings in the hub determine which messages are distributed to the clients. On this basis, the clients can then configure their own filters and alarm settings.

**Example**

If the hub filters messages originating from Europe, then only this information will reach the clients. Individual clients can then apply different filters, for example to display only CW messages or only messages for the 20m band. 
