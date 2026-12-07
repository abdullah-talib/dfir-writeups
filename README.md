# dfir-writeups

Investigation write-ups from public digital forensics and incident response challenges. Each write-up follows the same structure as a real incident report: scenario, evidence, method, timeline, findings and MITRE ATT&CK mapping.

> **Status: in progress.** Write-ups are added as I complete each investigation. I only publish write-ups for retired challenges or challenges whose rules allow it.

## Write-ups

| # | Challenge | Platform | Evidence type | Main skills | Status |
|---|---|---|---|---|---|
| 1 | *to be selected* | CyberDefenders | Windows disk image | Prefetch, Amcache, MFT, timeline | planned |
| 2 | *to be selected* | CyberDefenders | Memory image | Volatility 3, process and network analysis | planned |
| 3 | *to be selected* | Hack The Box Sherlocks | Event logs | Windows event logs, lateral movement | planned |
| 4 | *to be selected* | Malware-Traffic-Analysis.net | PCAP | Wireshark, Zeek, indicators of compromise | planned |

## Method

Every investigation follows the same steps:

1. **Scope:** what question am I answering, and what evidence do I have?
2. **Integrity:** hash every evidence file before and after analysis.
3. **Triage:** quick wins first (event logs, prefetch, browser history, running processes).
4. **Deep analysis:** build a timeline from multiple artefacts and confirm each finding with a second source.
5. **ATT&CK mapping:** map each attacker action to a technique.
6. **Report:** findings a manager can act on, plus technical detail and indicators of compromise.

## Toolkit

- [Eric Zimmerman's tools](https://ericzimmerman.github.io) (MFTECmd, PECmd, AmcacheParser, EvtxECmd, Timeline Explorer, Registry Explorer)
- [Volatility 3](https://volatility3.readthedocs.io)
- [Autopsy](https://www.sleuthkit.org/autopsy/)
- [Wireshark](https://www.wireshark.org) and [Zeek](https://zeek.org)
- [CyberChef](https://gchq.github.io/CyberChef/)

## Template

New write-ups start from [TEMPLATE.md](TEMPLATE.md).

## License

[MIT](LICENSE)
