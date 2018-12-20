* Connect the oscilloscope to PC via USB cable.
* Launch PicoScope6 software.
* Add more hardware buffers so that more FlexRay frames can be captured. 
  - From "Tool" menu, open "Preferences" dialogue, set "Maximium Waveforms" to a big number, for Pico 2204A, the maximium value is 5000.
  - ![](https://i.ibb.co/kQxj4Vy/buffer-setting.png)
* From "View" menu, click "View Properties" button to open the properties window. This will shown the current sample rate on scope. For FlexRay decoding, the sample rate should be at least 50M bps.
![](https://i.ibb.co/Lzvnsj0/view-properties.png)
* Connect the scope to the BP or BM port on FlexRay bus via a high speed probe.
  - Connect the BNC header of the probe to channel A port on the scope.
  - Connect the other side of the probe to the BP or BM port on FlexRay bus, connect the scissor to a reliable ground point.
![](https://i.ibb.co/NWXhRM0/probe.png)
* Start capturing. Wait until the waveform of FlexRay frames can be seen in waveform window.
* Enable FlexRay frame decoding.
  - From "Tool" menu, open "Serial Decoding" dialogue.
  ![](https://i.ibb.co/sp4ymQJ/serial-decode.png)
  - Click "Create" button, add a FlexRay decoder.
    - Choose Channel A
    - The threshold should be auto detected, if not, set it to 2.0v
     - Set buad rate t0 10M bps.
  ![](https://i.ibb.co/TKjx2hD/flexray-decode.png)
  - Enable the decoder.
  - The "Serial Decoding" window will be shown at the below of main window.
* Change "Collection Time" util there are FlexRay frames decoded succesfully in "Serial Decoding" window. For Pico 2204A , collection time has to be set to 10μs/div, the sample rate is 50Mbps.
![](https://i.ibb.co/rtXRnfz/collection-time.png)
* Wait until there are enough frames have been gathered into the waveform buffers. The current used number of buffer is shown on the toolbar.
![](https://i.ibb.co/qBcPPKH/buffers-used.png)
* Stop capture.
* Disonnect the probe from FlexRay bus.
* In "Serial Decoder" window,
  - Change "Current Buffer" to "All Buffers", so that we can see all the captured FlexRay frames.
  - Click "Filter" button to enable filter, enter "1" into Frame CRC value, so that frames with incorrect CRC can be filtered out.
* Save the waveform to .pdata file, so that the waveforms can be replayed and shared with others.
