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
<img width="1280" height="692" alt="buffer_over_flow_script" src="https://github.com/user-attachments/assets/93180bf6-cccd-4fc3-95c6-9295f9b94080" />
<img width="1280" height="692" alt="offset_script" src="https://github.com/user-attachments/assets/ae08951a-4de7-48df-bc07-4f54e82f5db3" />
<img width="1024" height="768" alt="offset_return_EIP" src="https://github.com/user-attachments/assets/0bc1964a-e198-49d0-b461-d067427484ab" />
<img width="1280" height="692" alt="script_overwriting_EIP" src="https://github.com/user-attachments/assets/63d62268-1be3-4f9b-8b36-6a332d09f9ad" />
<img width="1024" height="768" alt="EIP_overwritten" src="https://github.com/user-attachments/assets/766e60ec-204a-4aa6-ab9c-cb022a346353" />
<img width="1280" height="692" alt="script_badchars" src="https://github.com/user-attachments/assets/49839454-43c2-483a-b0ae-55ce4fb6a8fe" />
<img width="1024" height="768" alt="Badchars" src="https://github.com/user-attachments/assets/112db3ba-1c86-4ad5-ba6d-0f5420f47bc4" />
<img width="1280" height="692" alt="Gainig_control_EIP_script" src="https://github.com/user-attachments/assets/c546b638-041d-4ab5-85e7-8682803d3349" />
<img width="1024" height="768" alt="Gaining_control_EIP" src="https://github.com/user-attachments/assets/3bc5aa0f-2757-405e-ab15-1171b99a1d05" />
<img width="1280" height="692" alt="generated_shellcode_2_whoami" src="https://github.com/user-attachments/assets/ba81fcce-414a-4326-9be1-c51ef7eabd23" />
<img width="1280" height="692" alt="whoami" src="https://github.com/user-attachments/assets/96e9c794-4de0-4749-84c3-cf478c3e558a" />

## Defensive Recommendations and Remediation
Understanding these Vulnerabilities is the first step towards prevention. Key defenses include:
**Secure Coding Practices:** Utilizing bounds-checking functions (e.g 'fgets' instead of 'gets').
**Memory protections:** Implementing Address Space LayoutRandomization(ASLR) and Data Execution Prevention.(DEP)
**Compiler Flags:** Using stack canariesand other modern compiler-level protections.
















