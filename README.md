## Detection as Code - Firewall Daily Backup Checker

### Reason for Implementation

- There are operation activities that requires me to daily check whether the firewall backup happened as it should have every night after-hours. The issue is that this is a manual task, requires me to go to a specific directory, find the XML files that are by the firewall and open it up to see if the file will have content. We can also check by the file size without actually opening the file since sometimes the backup fails.

### Query Instructions

- Line 11
    - We have 2 Firewalls, each one has 2 virtual instances for redundance, which means we have 4 firewalls in practice, which means I have to check 4 files.
- Line 12
    - Use your DeviceName as this one is a placeholder.
- Line 13
    - Regex that extracts the exact match I need from the <b>InitiatingProcessCommandLine</b> column and stores it in ExtractedFileName
- Line 14
    - Commented out the FileSize because the File Size provided by the <b>DeviceProcessEvents</b> is not accurate. This is what I need to improve and will do so in future versions. I did have a query that uses <b>DeviceFileEvents</b> table and it would provide me with this data but we are doing some changes in the environment and I'm not sure if this could be the reason why the data is no longer routing through that table.

<br/>
<img align="left" alt="Detections.ai logo" width="120px" src="https://detections.ai/detections-logo-navbar.svg"/>
<br/>

- [Link to this contribution](https://detections.ai/rules/019c4f88-55e8-765b-8a45-816d78ba1937)