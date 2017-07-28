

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
* SiliconLabs lib ported to RIOT as a package
* TX and RX for nrf52 in IEEE 802.15.4 mode
* Port of `gnrc_netif2` to GNRC
* Repositories
  * Dimitri Nahm
    * https://github.com/RIOT-OS/RIOT/pull/7425
  * Martine Lenders
    * https://github.com/RIOT-OS/RIOT/pull/7370
    * https://github.com/RIOT-OS/RIOT/pull/7404
    * https://github.com/RIOT-OS/RIOT/pull/7409
    * https://github.com/RIOT-OS/RIOT/pull/7410
    * https://github.com/RIOT-OS/RIOT/pull/7414
    * https://github.com/RIOT-OS/RIOT/pull/7417
    * https://github.com/RIOT-OS/RIOT/pull/7419
    * https://github.com/RIOT-OS/RIOT/pull/7424

## ICNLoWPAN
- 

## NFN Execution Control
- 

## ICN Cloud
- 

## Low Power Modes/Energy Harvesting/Timer Support
- https://github.com/RIOT-OS/RIOT/pull/7420