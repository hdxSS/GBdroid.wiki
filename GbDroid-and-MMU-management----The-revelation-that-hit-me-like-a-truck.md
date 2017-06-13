I'M DUMB! 


I was wondering why GBDroid wasn't accessing other memories slots than the Rom bank0 (for tetris at least) 

Well, after putting a little work on the CPU side of things and after laying my initial an naive MMU method I came to a conclusion... 

WHILE READING A ROM IT PASSES INFORMATION TO REGISTERS, FROM REGISTERS AND TO A MEM ADDRESS

Why this seems like a big deal you are asking?...., well this is the point most people get stuck. Their emulator is mature enough to step a ROM cart, both Registers and flags are working and have the exact same value as your other's fellow emulators but why.... Is mine stuck in a loop? Why [Pc] doesn't access the VRAM


Whyyyyyyyyyyyyy?? 


THE THING you don't realize is... It shouldn't.... PC is where we are at. The only way to access a memory element besides the Rom cart is that an opcode commanded a register to write or fetch a register. (don't quote me on this, I'm still learning but this way it makes a lot more of sense) we'll and to be able to switch from tasks on the fly we need???   **INTERRUPTIONS MAN** and I know when you started you thought this was a topic for later, that you would be fine not having sound or serial comms, but nope it's time to get wet! 

So backing down a bit...

If some number is pushed into a REGISTER it means you are writing a value into it... 

Yeah I know, what's the big news about that... Well, now you combine your registers and have a 16bit entity that will be holding a maximum 0xFFFF number... 


Seems familiar?? It should, so far you are here


Now after a while,  your correctly implemented,  CPU will start looping like crazy while adjusting the registers values, furthermore you should encounter a few Load 8bitReg / 16bitReg to $xx, $aabb 


Now if you think about it a Register only contains a snapshot of a realtime value. REGISTERS are not arrays so their function is to store an inmediate value. LATER ON, **IF** and **WHEN** the program needs that exact value in an address, it will call a WRITE TO MEM Opcode likes the ones I previously described. 

These one's are responsible for creating the sprites in the reserved sprite/map memory,  and while they are being executed the program shouldn't be able of triggering interrupts. 

That awful JR NZ loop you went into was just to prepare a given value on the register before it's stored on the memory. 


So, logic dictates... Even if you are not concentrating on Interrupts, you should at least map three


The Interrupt enabler

The Interrupt disabler

And the Interrupt Flag (the one that stores which one is which) 

After you've done that you will see what's actually going on... 


If you are a debugger junkie like me, you should also take the time to create an if case for each Interrupt flag value, this way you will know exactly what the game wants you,  THE PROGRAMMER to implement 

Haha sounds like it should be backwards, but that's today subway revelation =) 

]-[Dx

