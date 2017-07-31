

## CoRE Resource Discovery
* implementation of CoRE Resource Directory (RD) in Javascript for node.js and Node-RED:
  * RD: https://github.com/Ell-i/coap-rd
  * Node-RED node: https://github.com/Ell-i/node-red-contrib-coap-rd
* Upstream fixes to `node.js` and `libuv`:
  * https://github.com/nodejs/node/pull/14500
  * https://github.com/libuv/libuv/pull/1445
* CoRE RD client in RIOT:
  * simple registration: https://github.com/RIOT-OS/RIOT/pull/7406
  * full client: https://github.com/RIOT-OS/RIOT/pull/7428
* Fixes and enhancements to `gcoap` and `nanocoap`:
  * https://github.com/RIOT-OS/RIOT/pull/7408
  * https://github.com/RIOT-OS/RIOT/pull/7407
  * https://github.com/RIOT-OS/RIOT/pull/7402
  * https://github.com/RIOT-OS/RIOT/pull/7413
  * https://github.com/kaspar030/sock/pull/16
  * https://github.com/kaspar030/sock/pull/17
  * https://github.com/kaspar030/sock/pull/18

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