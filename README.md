# Vulnserver Security Assessment

This respository documents a security analysis of the Vulnserver application, focusing on identifying and understanding memory curruption vulnerabilties for educational purposes.

## project overview
The objective of this project is to perform a controlled security assessment of Vulnserver to understand how stack-based buffer overflows occurs and how they can be mitigatedin a windowsenvironment.

**Target OS:** Windows (Lab Environment)
**Software:** Vulnserver
**Analysis Tools:** Immunity Debugger, mona.py
**Scripting:** Python

## Methodology
The assessment follows a standard research workflow:
1. **Spiking and Fuzzing:** Identifying input commands that cause unexpected application behaviors
2. **Crash Analysis:** Using a debugger to analyse the state of the CPU registers at the time of the crash.
3. **Offset identification:** Determining the exact point of memory corruption.
4. **Constraints Identification:** Identifying "bad characters" that affect how the application proccesses input.
5. **Execution Flow Cntrol:** Location suitable memory instructions to redirect application execution in a controlled lab setting.

 ## key findings and screenshots
 Documentaton of the analysis process, including debugger views and memory maps
