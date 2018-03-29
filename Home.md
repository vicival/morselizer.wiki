The MORSELIZER is an asynchronous Morse training software for Arduino Uno, based on interrupts and Timer1.

It doesn't use the delay() function so it morselizes random letters or whatever it receives through its 
serial() interface, in a non blocking manner (asynchronous) meaning there's plenty of computing power left
(and space) for other purposes too...