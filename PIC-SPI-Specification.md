The following is a specification for a proposed PIC-based 8-bit Bus-based SPI interface.  It is temporarily hosted on the pic-uart wiki until such a time as a separate repository is created for the pic-spi project.

***

The pic-spi system uses four addresses on an 8-bit memory bus.  They are as follows:

* Address 0:  Reads as a status register, writes as a control register
* Address 1:  Reads and writes as data
* Address 2:  Reads and writes as the LSB of the clock divider
* Address 3:  Reads and writes as the MSB of the clock divider

The master clock of the pic-spi runs at approximately 16 MHz.  The SPI clock is derived by dividing this number by the 16-bit value stored in the 16-bit register addressed in address 3 and 4.  The actual divisor is one greater than the value stored in this register.  So a value of 1 will actually divide the clock by 2.  The maximum supported clock frequency is limited to 8 MHz.

SPI is a bidirectional protocol.  In other words, for every byte that is transmitted (or received), another byte is simultaneously received (or transmitted).  Some devices are inherently read-only (like an ADC) but still need to have data written to them for configuration and command.  Other devices are inherently write-only (like a DAC) and may not need to be physically connected to a read line unless it is desired to receive status information from them.

SPI is also a master/slave protocol.  In this arrangement, the master is the only device that is capable of initiating communications on the SPI bus.  Typically, the CPU is the master and the peripheral is a slave device, but there may be exceptions, especially in multiprocessor environments.  The initial implementation of pic-spi will support master-mode, with slave-mode being added later on the development path.

The physical layer of the SPI protocol consists of four connections between the master and slave devices:

1. MISO:  Master in, slave out
2. MOSI:  Master out, slave in
3. SCLK:  Serial clock
4. SS:    Slave select

From the point of view of the CPU on the 8-bit data bus, data transfer using the pic-spi proceeds as follows:

1. The CPU configures the pic-spi by writing to the config register (address 0).  Two bits of the config register are used to specify which of up to four slaves will be addressed by the SPI port.
2. The CPU waits for the SPI idle flag to go high (this may also be configured to generate an interrupt).
3. The CPU writes to the data register (address 1).  This is always necessary, even if it is desired to only use the data that is read from the device.  This write initiates the process of sending/receiving data on the SPI bus.
4. The CPU waits for the SPI idle flag to go high (this may also be configured to generate an interrupt).
5. If received data is sought, the CPU reads from the data register (address 1).  This is optional.  However, if this step is performed and interrupts are enabled, another interrupt will be generated when the idle flag goes high again.
6. We loop back to step 2 (or 3 if step 5 is skipped) until the transfer has been completed.

The meaning of the bits in the configuration register are as follows:

* Bit 7:  chip enable
* Bit 6:  irq enable (generate interrupts)
* Bit 5:  clock polarity
* Bit 4:  sample polarity
* Bit 3-2:  clock prescaler
* Bit 1-0:  slave select

The meaning of the bits in the status register are as follows:

* Bit 7:  idle/interrupt flag (cleared on read/write of data register)
* Bit 6:  receive data available flag (cleared on read of data register)
* Bit 5:  receive data overflow flag (cleared on read of data register)
* Bit 4:  reserved
* Bit 3:  reserved
* Bit 2:  reserved
* Bit 1-0:  slave select

When slave mode is supported in the future, bit 7 of the configuration register will become a mode selection (1=master mode, 0=slave mode) and bits 3-0 will become available for use in this mode.  Additionally, the meaning of some of the bits in the status register may change depending on which mode is active as necessary.
