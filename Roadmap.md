### Roadmap to the next release

- **removing Dependency between SCSICommand and SCSIDevice**
  - this is basically a thing that is just ugly, we hide the execution of the cdb (what is done in the device) inside the command class. A Command should only provide the cdb and the marshall/unmarshall methods, then the command should be handled by the device.