# ASM

ASM is the Attached Storage Manager on webOS. In older homebrew discussions the
same abbreviation also refers to a security issue in the service's audio metadata
handling.

## Which issue does a report describe?

[CVE-2023-6319](https://nvd.nist.gov/vuln/detail/CVE-2023-6319) identifies the
Attached Storage Manager issue. The public disclosure lists specific builds across
webOS 4 through 7. A major version alone cannot establish the status of another
build.

The [project timeline](/rooting/exploits/#asm-command-injection) records a firmware
fix before public disclosure. This explains why a guide published in April 2024
can describe a problem already fixed in March.

## ASM and DejaVuln

The names sometimes appear together because the services had similar metadata
handling. DejaVuln refers to CBox. Treat them as separate issues when reading a
release note. A statement about the ASM fix only answers the ASM question.

* Previous
    * [Rooting overview](/guides/rooting/)
