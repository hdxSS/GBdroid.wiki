Coming from chip8 or any other lesser console than Gameboy you will inevitably find some oddities
For 1 the memory has to be split in given sections or banks as each section store specific information. 

This is by far the most daunting task when attempting to emulate a new system you are not familiar with for the first time. 

The idea for an MMU is quite simple, but you have to think about it logically in order to make sense out of it

First you must have containers for the target memory address and one for the container where you want to save it. 

Second you need to understand that there will be times where you are gonna want to READ and others when you will want to WRITE, from and to the memory. This may be giving you an idea of what you need and how to implement it... But this is just the MMU. 

Now, what I meant with containers is this. Realistically you can't know whether a register, 8 bit inmediate or another entity will try to address the memory. That's why you have to account for every case.

Take in consideration that memory is a char type with values ranging from 0-255 on each element. 
As for the array length it should be 0xFFFF as maximum. NOW... this means the pointer to a memory address can be SHORT in length, but the container should be of char type. This will be really important when you try to wrap your head around those pesky LD (R), nn

So, to quick recap, you have your structure that allows you to read and write, your memory pointer and your container. You should be ready to tackle MMU management at a bare minimum, maybe you could do cout or printf to get some feedback back at what memory bank is it trying to read or write off to

When you think you are home free and understand everything there is to understand about the Gameboy, is when it throws you yet another curve ball. 

I/O registers

As of now you've only dealt with CPU registers //continued
