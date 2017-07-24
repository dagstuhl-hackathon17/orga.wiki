
Planning page for the OpenWSN 6TiSCH porting efforts to RIOT

# Work Packages
Please add in the "pointer" column a link to the repository/branch where the feature is implemented (or an PR).

|   | Description  | Pointer | Status|
|---|---|---|---|
| 1 | Timer |   |   |   | 
| 2 | Radio |   |   |   | 
| 3 | EUI64 |   |   |   | 
| 4 | Scheduler |   |   | 
| 5 | Networking |   |   |   
| 6 | UART (OpenVisualizer) |   |   |     
| 7 | LEDs |   |   |     
| 8 | Radio Base Mode

## Timer
* implement openwsn sctimer 
* what is the best timer for implementing sctimer?
  * xtimer
  * rtt
  * periph_timer
      * comes with restrictions for native

## Radio
*
*
*

## EUI64
*
*
*

## Scheduler
*
*
*

## Networking
*
*
*

## UART (OpenVisualizer)
*
*
*

## LEDs
*
*
*

## Radio Base Mode
* What exactly is base mode? What's the difference to just disabling the ACK request bit?
* How is the ACK handling in OpenWSN?
* [AT86RF231 Datasheet](http://www.atmel.com/images/doc8111.pdf)
* Thomas Eichinger started efforts on supporting base mode for the AT86...

# Repositories
Fork Peters fork and follow gitflow (PRs, etc.)

* [RIOT](https://github.com/PeterKietzmann/RIOT/tree/OpenWSN_port)
* [OpenWSN Firmware](https://github.com/PeterKietzmann/openwsn-fw/tree/RIOT_port)

