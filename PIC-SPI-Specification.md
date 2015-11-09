The following is a specification for a proposed PIC-based 8-bit Bus-based SPI interface.  It is temporarily hosted on the pic-uart wiki until such a time as a separate repository is created for the pic-spi project.

***

The pic-spi system uses four addresses on an 8-bit memory bus.  They are as follows:

Address 0:  Reads as a status register, writes as a control register
Address 1:  Reads and writes as data
Address 2:  Reads and writes as the LSB of the clock divider
Address 3:  Reads and writes as the MSB of the clock divider

The master clock of the pic-spi runs at approximately 32 MHz.  The SPI clock is derived by dividing this number by the 16-bit value stored in the 16-bit register addressed in address 3 and 4.  The actual divisor is one greater than the value stored in this register.  So a value of 1 will actually divide the clock by 2.

SPI is a bidirectional protocol.  In other words, for every byte that is transmitted (or received), another byte is simultaneously received (or transmitted).  Some devices are inherently read-only (like an ADC) but still need to have data written to them for configuration and command.  Other devices are inherently write-only (like a DAC) and may not need to be physically connected to a read line unless it is desired to receive status information from them.

SPI is also a master/slave protocol.  In this arrangement, the master is the only device that is capable of initiating communications on the SPI bus.  Typically, the CPU is the master and the peripheral is a slave device, but there may be exceptions, especially in multiprocessor environments.  The initial implementation of pic-spi will support master-mode, with slave-mode being added later on the development path.

The physical layer of the SPI protocol consists of four connections between the master and slave devices:

1. MISO:  Master in, slave out
2. MOSI:  Master out, slave in
3. SCLK:  Serial clock
4. SS:    Slave select

From the point of view of the CPU on the 8-bit data bus, data transfer using the pic-spi proceeds as follows:

1. The CPU configures the pic-spi by writing to the config register (address 0).  Two bits of the config register are used to specify which of up to four slaves will be addressed by the SPI port.

