| Title                   | Arm Trusted Firmware exposure to speculative processor vulnerabilities using cache timing side-channels  |
| :---                    | :--- |
| CVE ID                  | CVE-2017-5753 / CVE-2017-5715 / CVE-2017-5754 |
| Date                    | 03 Jan 2018 (Updated 11 and 18 Jan 2018) |
| Versions Affected       | All, up to and including v1.4 |
| Configurations Affected | All |
| Impact                  | Leakage of secure world data to normal world |
| Fix Version             | [Pull Request 1214] and [Pull Request 1228] |
| Credit                  | Google / Arm |

This security advisory describes the current understanding of the Arm
Trusted Firmware (TF) exposure to the speculative processor vulnerabilities
identified by [Google Project Zero](https://googleprojectzero.blogspot.co.uk/).
To understand the background and wider impact of these vulnerabilities on
Arm systems, please refer to the
[Arm Processor Security Update](http://www.arm.com/security-update).


### Variant 1 ([CVE-2017-5753](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-5753))

At the time of writing, no vulnerable patterns have been observed in
upstream TF code, therefore no workarounds have been applied or are planned.


### Variant 2 ([CVE-2017-5715](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-5715))

Where possible on vulnerable CPUs, Arm recommends invalidating the branch
predictor as early as possible on entry into the secure world, before any
branch instruction is executed. There are a number of implementation defined
ways to achieve this.

For Cortex-A57 and Cortex-A72 CPUs, [Pull Request 1214] invalidates the branch
predictor when entering EL3 by disabling and re-enabling the MMU.

For Cortex-A73 and Cortex-A75 CPUs, [Pull Request 1214] invalidates the branch
predictor when entering EL3 by temporarily dropping into AArch32 Secure-EL1
and executing the `BPIALL` instruction. This workaround is signifiantly more
complex than the "MMU disable/enable" workaround. The latter is not effective
at invalidating the branch predictor on Cortex-A73/Cortex-A75.

On Juno R1 we measured the time spent in the secure world servicing a
`PSCI_VERSION` SMC using the above 2 workarounds on Cortex-A57. Although the
`BPIALL` instruction is not effective in invalidating the branch predictor on
Cortex-A57, the drop into Secure-EL1 with MMU disabled that this workaround
entails effectively does invalidate the branch predictor. Hence this is a
reasonable comparison. The results were as follows:

| Test | Time (ns) |
| :--- | :--- |
| PSCI_VERSION baseline | 515 |
| PSCI_VERSION with "MMU disable/enable" | 910 |
| PSCI_VERSION with "BPIALL at AArch32 Secure-EL1" | 1227 |

We are investigating the specification and implementation of a more optimised
"Variant 2 workaround SMC" that will not incur the normal overhead of an SMC,
for example by having minimal general purpose register saving/restoring.
This SMC will be discoverable by the normal world.

Note that if other privileged software, for example a Rich OS kernel,
implements its own branch predictor invalidation during context switch by
issuing an SMC (to execute firmware branch predictor invalidation), then there
is a dependency on this PR being deployed in order for those workarounds to
work. If that other privileged software uses the "MMU disable/enable"
workaround directly, there is no such dependency. Therefore we expect that
workaround to be used where possible.

Due to the high severity and wide applicability of this issue, the above
workarounds are enabled by default (on vulnerable CPUs only), despite some
performance and code size overhead. Platforms can choose to disable them at
compile time if they do not require them.

For vulnerable AArch32-only CPUs (for example Cortex-A8, Cortex-A9 and
Cortex-A17), the `BPIALL` instruction should be used as early as possible on
entry into the secure world. Note that the `BPIALL` instruction is not
effective at invalidating the branch predictor on Cortex-A15. For that CPU,
set `ACTLR[0]` to 1 during early processor initialization, and invalidate the
branch predictor by performing an `ICIALLU` instruction.

On AArch32 EL3 systems, the monitor and secure-SVC code is typically tightly
integrated, for example as part of a Trusted OS. Therefore any Variant 2
workaround should be provided by vendors of that software and is outside
the scope of TF. However, an example implementation in the minimal AArch32
Secure Payload, SP_MIN is provided in [Pull Request 1228].

Other Arm CPUs are not vulnerable to this or other variants. This includes
Cortex-A53, Cortex-A55, Cortex-A32, Cortex-A7 and Cortex-A5.

For more information about non-Arm CPUs, please contact the CPU vendor.


### Variant 3 ([CVE-2017-5754](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-5754))

This variant is only exploitable between Exception Levels within the same
translation regime, for example between EL0 and EL1, therefore this variant
cannot be used to access secure memory from the non-secure world, and is not
applicable for TF. However, Secure Payloads (for example, Trusted OS) should
provide mitigations on vulnerable CPUs to protect themselves from exploited
Secure-EL0 applications.

The only Arm CPU vulnerable to this variant is Cortex-A75.

[Pull Request 1214]: https://github.com/ARM-software/arm-trusted-firmware/pull/1214
[Pull Request 1228]: https://github.com/ARM-software/arm-trusted-firmware/pull/1228
