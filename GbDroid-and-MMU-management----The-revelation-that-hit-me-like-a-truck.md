I'M DUMB! 


I was wondering why GBDroid wasn't accessing other memories slots than the Rom bank0 (for tetris at least) 

Well, after putting a little work on the CPU side of things and after laying my initial an naive MMU method I came to a conclusion... 

WHILE READING A ROM IT PASSES INFORMATION TO REGISTERS, FROM REGISTERS AND TO A MEM ADDRESS

Why this seems like a big deal you are asking?...., well this is the point most people get stuck. Their emulator is mature enough to step a ROM cart, both Registers and flags are working and have the exact same value as your other's fellow emulators but why.... Is mine stuck in a loop? Why [Pc] doesn't access the VRAM


Whyyyyyyyyyyyyy?? 


THE THING you don't realize is... It tries, but you don't allow it. **INTERRUPTIONS MAN**


Allow me to explain. 

If some number is pushed into a REGISTER it means you are writing a value into it... 

Yeah I know, what's the big news about that... Well, now you combine your registers and have a 16bit entity that will be hold a maximum 0xFFFF number... 


Seems familiar?? It should, so far you are here


Now after a while your correctly implemented CPU will start looping like crazy while adjusting the registers values, furthermore you should encounter a few Load 8bitReg / 16bitReg to $xx, $aabb 


Now if you think about it a Register only contains a snapshot of a realtime value. REGISTERS are not arrays so their function is to store an inmediate value 