Using the IMC DSL to generate IMC plans specfications.

A IMC plan consists in a sequence of manuevers understood by the vehicles. 
Maneuvers supported by the DSL and their respective methods: 
* Goto `goTo`
* Loiter `loiter`
* StationKeeping `skeeping`
* Popup `popup`
* Launch `launch`
* CompassCalibration `compassCalibration`
* YoYo `yoyo`
* Rows `rows`

In the definition of each maneuvers there is also support for global parameters as location, id, speed, z and payload requirements. Maneuvers specific parameters can also be defined and varies according to each maneuver specification.

All IMC maneuvers and their parameters are defined in the [IMC Documentation](http://lsts.pt/docs/imc/imc-5.4.11/Maneuvering.html).

