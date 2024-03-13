# Testing the PiDP-10 - lights and switches

Sample program:
```
d 1000 MOVEI 0,777
d 1001 ROT 0,1
d 1002 DATAO PI,0
d 1003 MOVEI 2,700000
d 1004 JFCL
d 1005 SOJN 2,1004
d 1006 JRST 1001
```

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
Push REPT.  
Hold down CONT.  
⟹ Program should run slowly.  
Release REPT.

### Start with SING INST
Push STOP.  
Push SING INST.  
Push START.  
⟹ Program should execute one instruction at the beginning.  
⟹ RUN light should remain off.
