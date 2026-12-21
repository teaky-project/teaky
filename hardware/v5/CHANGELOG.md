# Changes between PCB revisions

This documents changes that have been made between versions.

## V5

* [√] Change numbering scheme
* [√] Replace 0201 components with 0402
* [√] Replace bare MCU with module
* [√] Add buzzer
* [√] Reassign GPIOs:
  * `MCU_TO_GNSS`: GPIO17 -> GPIO5
  * `GNSS_RESET`: GPIO5 -> GPIO17
  * `CAN_STB`: GPIO1 -> GPIO16
  * `CAN_TERM_EN`: GPIO16 -> GPIO1
  * GPIO22: `SD_CD` -> `BUZZER`
* [√] Reduce buck from 15 uH to 4.7 uH
