

## CoAP Resource Discovery
- https://github.com/Ell-i/coap-rd
- 

## TSCH
* introduced adaption layer to OpenWSN
  * supports led/debug pins
  * supports EUI64 generation
  * partial slotted UART supports
    * requires support for OpenWSNs binary encoding
  * ported OpenWSN sctimer (based on RIOTs periph_rtt timer)
  * full netdev support
  * untested and unmerged sock support
* remaining work:
  * fixing bugs 
  * finish open items, clean up, testing
  * documentation
* RIOT and OpenWSN-FW Repositories of Peter Kietzmann treated as "origin"
  * developers branch against these repositories
  * open pull requests against Peter Kietzmanns forks
  * final version will be PR'ed from Peter Kietzmanns repositories
* Developer repositories
  * Peter Kietzmann
    * https://github.com/PeterKietzmann/RIOT/tree/OpenWSN_port_extra_apps_uart_tmp
    * https://github.com/PeterKietzmann/RIOT/tree/OpenWSN_port_extra_apps
    * https://github.com/PeterKietzmann/RIOT/tree/OpenWSN_port
    * https://github.com/PeterKietzmann/openwsn-fw/tree/RIOT_port_uart_tmp
    * https://github.com/PeterKietzmann/openwsn-fw/tree/RIOT_port
  * Oleg Hahm
    * https://github.com/OlegHahm/RIOT/tree/peter_und_der_wolf
    * https://github.com/OlegHahm/openwsn-fw/tree/deine_mutter_frisst_bugs_zum_fruehstueck
  * Michael Frey
    * https://github.com/mfrey/RIOT/tree/OpenWSN_port
    * https://github.com/mfrey/openwsn-fw/tree/RIOT_port_LED_support

## netdev
* Repositories
  * Dimitri Nahm
    * https://github.com/RIOT-OS/RIOT/pull/7425

## ICNLoWPAN
* CCN-lite V2
  * finished port to RIOT
  * Doxygen
* NDN Packet Format Compression
  * discussed and drafted an initial compression scheme
    * name compression
      * reduce alphabet
    * header compression
      * remove TLVs as they are too verbose
      * introduce compression header (1 or 2 bytes) in front of NDN packet
* Wireshark Dissector
  * implemented initial dissector to parse NDN compression header

## NFN Execution Control
- 

## ICN Cloud
- 

## Low Power Modes/Energy Harvesting/Timer Support
- https://github.com/RIOT-OS/RIOT/pull/7420