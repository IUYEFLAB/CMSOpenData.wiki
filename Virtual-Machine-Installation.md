The advantage of Virtual Machine (VM) compared to Docker is that, one can access different versions of CMSSW releases.

# In Windows 10
While installing the VM in Windows 10, I have encountered a problem while booting as it is summarized as below:
```kernel panic - not syncing io-apic + timer doesn't work....```

The solution that worked is explained here: [Kernel panic not syncing: Fatal exception](https://www.youtube.com/watch?v=Uw99aafm1b4). The first solution was already as it should be, so the second solution running the given command in the Windows Powershell as administrator worked.



# In MAC