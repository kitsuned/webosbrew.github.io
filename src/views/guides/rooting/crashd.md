# crashd

The name in old guides refers to a chain involving crash reporting. The security
record for the cloud upload component uses a different name, `cloudupload`.

## Why the dates differ

The [project history](/rooting/exploits/#crashd) records community reports from
2022 and 2023 and a change to the Developer Mode jail in April 2024.
[CVE-2023-6318](https://nvd.nist.gov/vuln/detail/CVE-2023-6318) describes an
issue in the cloud upload service on specific builds. These dates describe
different events. The CVE covers one component of the older procedure.

## The firmware number stayed the same

The [jailer](/develop/guides/vocabulary/#jailer) determines what an app can reach.
Its configuration can change separately from the firmware. Two reports with the
same software version can therefore describe different app permissions.

If your own app crashes, use the [web inspector](/develop/guides/inspect-web-app/)
or [GDB](/develop/guides/gdb/) to capture the failure. A crash by itself says
nothing about the status of this historical issue.
