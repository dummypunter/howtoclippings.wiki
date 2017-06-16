```
# su vboxuser

$ vboxmanage list vms
"Nessus" {0661c74d-f3ca-45ea-ae18-ce65b7591ef3}
"ossec-vm-2.8.1" {85135daa-3558-49d0-a734-9ef7614d2b9a}
"Pvccsmanahr03" {6d896914-a5d7-40ee-8779-1ee0c497c68e}

$ vboxmanage snapshot "ossec-vm-2.8.1" list
   Name: OSSEC_10142015 (UUID: 6e710125-e4c1-4478-83d6-37c64ebf23c7) *
   Description:
After_Setup

$ vboxmanage snapshot "ossec-vm-2.8.1" delete OSSEC_10142015
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%

$ vboxmanage snapshot "ossec-vm-2.8.1" take 20170616 --description Before_upgrade --live
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Snapshot taken. UUID: 0fafb884-ff2a-44c7-978e-f7de321ed8eb

$ vboxmanage snapshot "ossec-vm-2.8.1" list
   Name: 20170616 (UUID: 0fafb884-ff2a-44c7-978e-f7de321ed8eb) *
   Description:
Before_upgrade
```