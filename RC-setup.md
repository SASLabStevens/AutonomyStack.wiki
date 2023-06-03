## RC Radio setup

We use the radio-based remote control setup in manual flight tests. 

In the VOXL-equipped drone (Neo), we use a [FrSky Taranis Q X7](https://www.frsky-rc.com/product/taranis-q-x7-2/) as the transmitter and a [FrSky X8R](https://www.frsky-rc.com/product/x8r/) as the receiver.

- The (current) setup for the switches and flight modes is as follows:
```
CH 5 on SF: armed/disarmed <=> up/down 
CH 6 on SA: Flight mode (Altitude/Manual/Position <=> up/middle/down)
CH 7 on SD: kill switch (null/null/kill <=> up/middle/down)
``` 

[[https://github.com/SASLabStevens/AutonomyStack/wiki/images/TaranisQX7.png|alt=TaranisQX7.png]]

For binding or any modifications of the settings including the flight modes check out the ModalAI's [instructions](https://docs.modalai.com/configure-rc-radio/) and [PX4 Flight Modes Overview](https://docs.px4.io/main/en/getting_started/flight_modes.html#multicopter).

### wiring
use the `SBUS` port of the [FrSky X8R](https://www.frsky-rc.com/product/x8r/) receiver and the VOXL flight core ports as specified [here](https://docs.modalai.com/flight-core-connections/#frsky-receiver-optional).

## RC Setup for VOXL2

- The (current) setup for the switches and flight modes is as follows:
```
CH 5 on SA: Flight mode (Altitude/Position/Manual <=> up/middle/down)
CH 6 on SD: kill switch (Kill/null/kill <=> up/middle/down)
``` 

![Voxl2 RC](https://github.com/SASLabStevens/AutonomyStack/wiki/images/voxl2_rc.jpg)

<div class="image-container">
    ![Voxl2 RC](https://github.com/SASLabStevens/AutonomyStack/wiki/images/voxl2_rc.jpg)
</div>


<style>
.image-container {
    max-width: 50%;
}
</style>


