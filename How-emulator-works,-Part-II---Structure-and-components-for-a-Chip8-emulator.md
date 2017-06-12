In part one we studied the relationship between variable type and sizes and also we put that knowledge to the test by creating the memory containers and the program counter.


By reading about registers you should have been able to also create the container variables for the V registers
,but again if the logic behind your selection is not clear... Well, I'll walk you through it. Don´t get used tho´ hand holding will just slow down your progress. As a rule to live by... Programmers must challenge themselves in order to keep growing, don´t stay on your confort zone or use the same approach twice to solve the same problem.

But i digress, onto registers! Okay let´s see 16 8 bit registers numbered 0-F, this is an easy one. We already now which 8bit countainer to use so we have several possible ways of doing it. Let´s explore two possible ways on implementing registers.

We could do:

    unsigned char V0, V1, V2, V3, V4, V5, V6, V7, V8, V9, VA, VB, VC, VD, VE, VF;

And we will be fine, we still have lots of room for variables in our program memory don´t we? 
NO! another golden rule while programming is be smart, code for your future self. Always imagine your code is going to be discovered in a few years by an IT archeaologist... You only had one chance to make a good impression and guess what...?? You blew it ahahah

So.. try to use your space efficiently, not only your code will be neater, but also it will be understandable and easy to follow. Remember longer programs don´t equate to working harder... or rather it does, but not in a good way

Another way we could approach or register creation is just using an array thus:

    unsigned char V[16];

An innate advantage of doing it this way is that we could refer to each object using Hex values, so if you want to assign a value to the VE register you just use:

    V[0xE] = 0xnn   (nn being a un unsigned number between 0 and 255)

To keep going we also need to understand a bit how a console works. Let's say you are playing space invaders, every time you destroy a ship, the game enters a subroutine prompting to increase your score and destroy de ship sprite from the screen, but also it has to be able to go back to where it was originally before entering the sub routine, so you can go on playing your game. To do this, and only exercising our logic deductive powers, we should be able to see what we need

First we need an structure which can hold several levels of **STACKED** sub routines
Only being able to Stack sub routines won´t do much unless you have some way of **ADDRESSING** it... so We also need an **STACK POINTER(SP)**. Finally, what we want to save on the STACK is a given address in memory. Let´s back down a bit

    unsigned char memory[4096];
    unsigned short PC;

An Address is, pardon de pun, Addressed by walking through the memory using the Program counter(PC), so if you want to access the **position** of and address you should say

    memory[PC]

Now don't get confused by this. 
PC is a unsigned short variable, while memory is a unsigned char variable. So how is that i'm combining them

To answer this you can just pop the calculator once more and use your logic powers! First memory it's an 8bit entity wich is declared as an array of 4096 positions, so by using PC you are just saying. HEY! i want to access 1 of those 4096 positions... and then save them to a container variable. THUS! that container variable should be of type???

    unsigned char I;

**WRONG**! Haha I'm sorry, allow me to take you on an hipothetical yourney. 
Let's say we use this way. Suppose I have an arbitrary string of numbers like this 

    AF 23 89 DE RT F2

We are on DE an we have to enter a subroutine, so using our trusty unsigned char we assign


    I = memory[pc];

Now, we are back from the subroutine... We are deep into an unknown address, but don't worry... Let's just jump to I... Except that 

    I = 0xDE

NICE! exactly what I wanted, now where was 0xDE??? Ohhh shiiiii#@$&







