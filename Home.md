## sampling rate
The sampling rate of an ADC (analog-to-digital converter) determines how often the ADC samples the analog signal it is converting to digital. The higher the sampling rate, the more accurate the digital representation of the analog signal will be, but also the more data will be generated.

To calculate the sampling rate, you need to know the following:

The resolution of the ADC, which is the number of bits it uses to represent the digital output.
The maximum frequency of the analog signal that the ADC is expected to handle.
The sampling rate is then calculated as follows:

sampling rate = 2 * maximum frequency * resolution

For example, if the ADC has a resolution of 16 bits and is expected to handle analog signals up to a maximum frequency of 1 kHz, the sampling rate would be:

sampling rate = 2 * 1000 * 16 = 32000 samples/second

It is important to note that the sampling rate should be at least twice the maximum frequency of the analog signal being converted, in order to accurately reconstruct the original signal using techniques such as digital signal processing. This is known as the Nyquist rate.
\\\\\\\\\


## the ADC0808 and ADC0809, 
are functionally identical except that the ADC0808 has a total unadjusted error of ±1⁄2 LSB and the ADC0809 has an unadjusted error of ±1 LSB. They are also related to their big brothers, the ADC0816 and ADC0817 expandable 16 chan- nel converters.


### ADC ADC0809 - input
tec times (issue 16) page 26 https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/tec_times_1990_03.pdf only a circit is shown , no notes on use or code.
 
![](https://github.com/SteveJustin1963/tec-ADC-DAC/blob/master/pics/cct1.png)

Basically an analogue to digital converter takes a snapshot of an analogue voltage at one instant in time and produces a digital output code which represents this analogue voltage. ADC with a resolution of 8 bits can encode an analog input to one in 256 different levels (28 = 256). The values can represent the ranges from 0 to 255 (i.e. as unsigned integers) or from −128 to 127 (i.e. as signed integer), depending on the application. https://en.wikipedia.org/wiki/Analog-to-digital_converter
An analog-to-digital converter (ADC) is used to convert an analog signal such as voltage to a digital form so that it can be read and processed by a microcontroller. Most microcontrollers nowadays have built-in ADC converters. our tec-1 with a z80 lacks this. The ADC on the Arduino is a 10-bit ADC meaning it has the ability to detect 1,024 (2^10) discrete analog levels. 

## ADC0809 
is an 8-channel, 8-bit A/D converter manufactured by National Semiconductor. It has an internal multiplexer, a resolution of 8 bits, and a conversion time of 100μs (clock is 640kHz), 130μs (clock is 500kHz). It is a CMOS monolithic successive approximation A/D converter and has 28 pins, dual in-line package. It has various input and output pins including 8 analog inputs, 8-bit digital output, address input lines, control signals for conversion start and stop, clock input and reference voltage pins. It uses a single +5V power supply.
 
 ### uses
- audio signal
- cable television signal
- CCTV signal
- computer monitor signal
- data signal
- facsimile signal
- joystick signal
- keyboard signal
- microwave signal
- optical signal
- photocopier signal
- printer signal
- radio signal
- satellite signal
- scanner signal
- telephone signal
- video signal
- wireless signal

## with robotics
- robotic arm
- read data from sensors
- interface with a computer
- control a motor
- read a switch position

## with neural biology
- electrical activity in neurons
- neurotransmitter levels
- electrical activity in the brain
- blood flow in the brain
- electrical activity in muscles

## with cnc equipment
1. To convert an analogue signal from a CNC machine into a digital signal that can be read by a computer.
2. To improve the accuracy of a CNC machine by converting analogue signals into digital signals.
3. To increase the speed of a CNC machine by converting analogue signals into digital signals.
4. To allow a CNC machine to be controlled by a computer program.

## Digital Signal Processors (DSPs) this is huge
The ADC can feed into special purpose microprocessors DSPs. This is where digital advantages take off. https://en.wikipedia.org/wiki/Digital_signal_processing They are used in every form of electronic product, from mobile phones and CD players to the automotive industry; medical imaging systems to the electronic battlefield and from dishwashers to satellites. Even the common optical mouse uses DSP. The DSP detects patterns in the images and examines how the patterns have moved since the previous image. Based on the change in patterns over a sequence of images, the DSP determines how far the mouse has moved and sends the corresponding coordinates to the computer. This feature can be extended into aerial videography to tell a drone how far its moved over a land image, or how much closer its to a target. Or help a simple robot see movement without to much image detail, for tracking or gesture recognition. 

- Voice control  US516P6 microcontroller 
It is a voice control module.SU-03T is a low-cost,low-power,small-size offline voice recognition module,which can be quickly applied to smart homes,all kinds of smart home appliances,toys,lamps and other products that require voice control.


## DAC DAC0808 - output
- feed into Cathode Ray Tube, TV etc, via a driver cct, https://easyeda.com/editor#id=89e45a1c31a44702ab1ef81ac46d8552
- feed into CRO
- to control the needle of a scanning electron microscope
- 


## Sampling a 2 x 16-bit A/D converter 
at a speed of 2 million samples per second using a 10 MHz Z80-like microprocessor is indeed a challenging task. Let's break down the key factors involved:

1. **Sampling Rate**: You want to sample at 2 million samples per second, which means you need to read and process 2 MSPS (Mega Samples Per Second). Each sample is 16 bits, so you need to handle 2 x 16 bits of data per sample cycle.

2. **Microprocessor Speed**: The Z80-like microprocessor operates at 10 MHz. This means it can execute 10 million instructions per second.

3. **Data Handling**: You need to read the data from the A/D converter, process it, and write it to memory. This involves fetching, processing, and storing data.

Now, let's analyze the feasibility:

**Sampling Rate vs. Microprocessor Speed**:
- With a 10 MHz clock, your microprocessor can theoretically execute 10 million instructions per second.
- Sampling at 2 MSPS means you have only 5 clock cycles available for each sample.

**Data Handling**:
- You have 2 x 16 bits of data to handle per sample.
- Reading 32 bits of data within 5 clock cycles is achievable, but it leaves very little time for processing and storing.

**Memory Bandwidth**:
- Writing 32 bits of data to memory in 5 clock cycles requires a high memory bandwidth, which might not be achievable with an 8-bit memory bus.

**DMA (Direct Memory Access)**:
- DMA can help offload some of the data transfer tasks from the CPU, but it still depends on the available memory bandwidth.

**Instruction Cycle Time**:
- Instruction cycle time becomes crucial. You'll need to optimize your code to minimize the number of instructions required for each data sample.

**External Logic**:
- To sample both converters simultaneously, you would likely need external logic to manage the synchronization and data routing.

In summary, achieving a sustained sampling rate of 2 MSPS with a 10 MHz Z80-like microprocessor could be challenging due to the tight timing constraints. You may need to consider:

1. Using external logic for data routing and synchronization.
2. Optimizing your code for minimal instruction cycles.
3. Ensuring your memory bus can support the required data transfer rates.

If the system requirements cannot be met with the existing hardware, you may need to explore faster microcontrollers or processors with wider data buses to handle the high-speed data acquisition effectively.

## solution
To achieve the goal of sampling a 2 x 16-bit A/D converter at a speed of 2 million samples per second with a 10 MHz Z80-like microprocessor, you'll need to carefully design your system and make use of various techniques. Here's a possible solution:

1. **External Logic for Data Muxing and Timing**:
   - Use external logic to multiplex the data from the two A/D converters into a single stream, so both converters can be sampled simultaneously.
   - Ensure that the external logic provides proper timing synchronization to align the data from both converters.

2. **DMA Controller**:
   - Implement a DMA controller to offload data transfer tasks from the CPU. This will help you achieve higher data transfer rates.
   - Ensure that the DMA controller can efficiently transfer data from the A/D converters to memory.

3. **Memory Interface**:
   - Use a memory interface with a wide data bus to support faster data transfer rates.
   - Consider using high-speed memory devices to minimize memory access times.

4. **Optimize Code**:
   - Write highly optimized assembly code to minimize the number of instructions required for each data sample.
   - Make use of pipeline techniques to overlap instruction fetch, decode, and execution.

5. **Parallel Processing**:
   - If possible, consider using a multi-core microprocessor or parallel processing techniques to distribute the computational workload.

6. **Use of FIFO Buffers**:
   - Implement FIFO (First-In, First-Out) buffers to temporarily store data between the A/D converters and memory to handle bursts of data.

7. **Clock Synchronization**:
   - Ensure that all components in your system are synchronized to the same clock source to prevent timing issues.

8. **Testing and Profiling**:
   - Rigorously test your system under various conditions and profile the code to identify bottlenecks and areas for optimization.

9. **Consider Hardware Upgrade**:
   - If the system still cannot meet the required data acquisition rate, consider upgrading to a more powerful microcontroller or processor with a higher clock speed and wider data bus.

10. **Real-Time Operating System (RTOS)**:
    - Implement a real-time operating system if your application requires precise timing and task scheduling.

11. **Signal Conditioning**:
    - Ensure that the analog front-end of your A/D converters is well-designed and properly conditioned to reduce noise and interference.

12. **Error Handling**:
    - Implement robust error-handling mechanisms to detect and handle any data acquisition or processing errors.

This solution involves a combination of hardware design, software optimization, and careful consideration of timing and synchronization. It's important to thoroughly test and validate your system to ensure it meets the desired sampling rate while maintaining data integrity.

## hw to do this
To achieve high-speed data acquisition from two 16-bit A/D converters and data processing with a 10 MHz Z80-like microprocessor, you'll need a combination of integrated circuits (ICs) to handle the various tasks efficiently. Here are some ICs you can consider for different aspects of your system:

1. **Microcontroller or Microprocessor**:
   - Choose a microcontroller or microprocessor with the following features:
     - At least 10 MHz clock speed.
     - External memory interface with a wide data bus.
     - DMA (Direct Memory Access) controller support.
     - Multiple timers for precise timing control.
   - Example: An ARM Cortex-M series microcontroller with the mentioned features could be a good choice.

2. **A/D Converters**:
   - Select high-speed, 16-bit A/D converters that can sample at 2 MSPS or higher. These should have a parallel output interface.
   - Example: The ADS8365 from Texas Instruments is a 16-bit, 2-MSPS A/D converter with a parallel output.

3. **External Logic and Data Muxing**:
   - You may need external logic to multiplex the data from both A/D converters and align their outputs.
   - Use logic gates or programmable logic devices (PLDs) for this purpose.

4. **DMA Controller**:
   - Choose a DMA controller IC that is compatible with your microcontroller and can efficiently transfer data from the A/D converters to memory.
   - Example: The DMAC (DMA Controller) within your microcontroller, if available, can be configured for this purpose.

5. **Memory**:
   - Select fast SRAM or SDRAM chips with a wide data bus to accommodate high-speed data transfer.
   - Ensure that the memory can handle the data rate required for your application.

6. **Clock Generation and Synchronization**:
   - Use clock generation ICs to generate precise clock signals for your A/D converters, microcontroller, and other components.
   - Ensure synchronization among all components.
   - Example: PLL (Phase-Locked Loop) ICs can generate stable clock signals.

7. **Signal Conditioning**:
   - Implement analog front-end components such as amplifiers, filters, and voltage references to condition the analog signals before they enter the A/D converters.

8. **FIFO Buffers**:
   - Employ FIFO buffer ICs to temporarily store data between the A/D converters and memory to handle bursts of data.

9. **Real-Time Clock (RTC)**:
   - Consider using an RTC IC to timestamp your data if time synchronization is crucial.

10. **Voltage Regulators**:
    - Use voltage regulator ICs to provide stable power supplies to your components.

11. **Error Detection and Correction**:
    - Incorporate error-checking ICs if data integrity is critical for your application.

12. **Parallel Interface ICs**:
    - Depending on your microcontroller and memory interface, you may need parallel interface ICs to efficiently transfer data between components.

13. **Communication Interfaces**:
    - If your application requires data communication, choose ICs for UART, SPI, I2C, or Ethernet, depending on your needs.

Remember to check the compatibility of these ICs with your microcontroller and other components. Additionally, consider power management, decoupling capacitors, and PCB layout techniques to ensure a reliable and high-speed data acquisition system.



## Ref
1. https://microdigisoft.com/microcontroller-8051-interfacing-adc0808-adc0809-with-microcontroller-at89s52/
- 



