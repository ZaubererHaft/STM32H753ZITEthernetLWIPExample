# STM32H753ZIT Ethernet+LWIP No RTOS

For all who are trying to set up Ethernet+LWIP using the STM32H753ZIT Nucleo 144 and searching an example for CMake, GCC, CubeMX 6.16.1 and without RTOS.

## The issues
Setting up Ethernet and LWIP using CubeMX seams to be easy but there are several things to consider:
1) The ethernet driver needs two DMA buffers for Receive and Transmit descriptors
2) The ethernet driver requires a memory pool (called `Rx buffers` in CubeMX and `Rx_PoolSection` in the generated code with GCC)
3) LWIP needs its own heap
4) Because of the ETH DMA controller, both memory types do not work from the DTCM memory
5) *CubeMX initializes the wrong pins for transmitting packages*!

## The solutions
1) In CubeMX go to `ETH` and define 
   * `0x30040000` as address for the Rx Descriptor
   * `0x30040100` as address for the Tx Descriptor
2) Under `ETH` define `0x30040200` as address for the Rx Buffer
3) Under `LWIP -> Key Options` set 
   * `LWIP_RAM_HEAP_POINTER` to `0x30020000` and
   * `MEM_SIZE` to `16*1024` Bytes
4) Configure the MPU to mark the
   * `LWIP_RAM_HEAP` as normal, non-cachable memory 
   * descriptors as shared-device device memory
   * default memory as normal, non-shareable, write-back memory (optional).
   
   Adjust the linker file s.t. the memory sections are correctly placed in the D2 SRAM:
   ```
   .lwip_sec (NOLOAD) : {
   . = ABSOLUTE(0x30040000);
   *(.RxDecripSection)
   
   . = ABSOLUTE(0x30040100);
   *(.TxDecripSection)
   
   . = ABSOLUTE(0x30040200);
   *(.Rx_PoolSection)
   } >RAM_D2
   ```
   (Optional): Change all `DTCM` regions to `RAM` in the linker file (not done in this repository) - this is recommended and also done in most examples but not necessary

   (Optional): Make the default memory region in the MPU normal and non-cachable - this is also done in most examples
 
5) This is the most difficult part and took hours to figure out
   * Newer CubeMX versions initialize the *wrong* GPIOs for `TX_EN` (PB11) and `TXD0` (PB12). These are *not* routed on the board. Instead, one has to manually switch the pins to `PG11 (TX_EN)` and  `PG13 (TXD0)`
   * This is the reason that some repositories use the old ethernet drivers - since the GPIOs are initialized in `ethernetif.c - HAL_ETH_MspInit`, old configurations may work
   * Here, a name was given to each ethernet GPIO and pinned to the correct output (compare `main.h`) 

## References
* [ST Community](https://community.st.com/t5/stm32-mcus/how-to-create-a-project-for-stm32h7-with-ethernet-and-lwip-stack/ta-p/49308)