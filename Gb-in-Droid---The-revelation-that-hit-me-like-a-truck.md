I'M DUMB! 


I was wondering why GbDroid wasn't accessing other memories slots than the Rom bank0 (for tetris at least) 

Well, after putting a little work on the CPU side of things and after laying my initial an naive MMU method I came to a conclusion... 

WHILE READING A ROM IT WRITES AND READ FROM REGISTERS NOT DIRECTLY INTO MEMORY

Why this seems like a big deal you are asking?...., well this is the point most people get stuck. Their emulator is mature enough to step a ROM cart, both Registers and flags are working and have the exact same value as your other's fellow emulators but why.... Is mine stuck in a loop? Why [Pc] doesn't access the VRAM


Whyyyyyyyyyyyyy?? 


THE THING you don't realize is... It tries, but you don't allow it. INTERRUPTIONS MAN


Allow me to explain. 

If some number is pushed into a REGISTER it means you are writing a value into it... 

Yeah I know, what's the big news about that... Well, now you combine your registers and have a 16bit entity that will be hold a maximum 0xFFFF number... 


Seems familia?? It should, so far you are here
//continued