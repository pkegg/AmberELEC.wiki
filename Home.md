Welcome to the 351ELEC wiki!
So - I think I figured out the CPU thing.  It took me a while to understand what was going on.  

The issue:
v - normal (1512000 is the "problem" - that's not see on the P):
```
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_available_frequencies 
1008000 1200000 1248000 1296000 1512000 
v - overclocked:
```
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_available_frequencies 
1008000 1200000 1296000 1368000
```
What I realized - is that 1512000 is a 'standard' stop on the device (at least in the normal kernel) that isn't getting deleted on the V.
You can see it's getting deleted for the P here: 
