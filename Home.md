# Testing the PiDP-10 - lights and switches

### Starting
Enter start address in address switches.  
Push START.  
⟹ Program should start running.  
⟹ RUN light should be on.

### Stopping
With program running, push STOP.  
⟹ Program should stop running.  
⟹ RUN light should turn off.

### Restarting
With start address still in address switches.  
Push START.  
⟹ Program should start from the beginning.  
⟹ RUN light should be on.

### Continue
Push STOP.  
⟹ RUN light should turn off.  
Push CONT.  
⟹ Program should continue where it left off.  
⟹ RUN light should turn on.

### Single stepping
Push STOP.  
⟹ RUN light should turn off.  
Push SING INST.  
Push CONT.  
⟹ Program should execute one instruction.  
⟹ RUN light should remain off.
Release STOP.  
Push CONT.
⟹ Program should continue where it left off.  
⟹ RUN light should turn on.
Push SING INST.
⟹ Program should stop.  
⟹ RUN light should turn off.

### Start with SING INST
Push STOP.  
Push SING INST.  
Push START.  
⟹ Program should execute one instruction at the beginning.  
⟹ RUN light should remain off.
