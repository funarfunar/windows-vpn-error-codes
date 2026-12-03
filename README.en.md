# Windows VPN error codes — measured dataset (English)

A record of VPN connection errors reproduced on Windows 11. Only tested conditions and observed results are included — no guesses, no second-hand claims.

- Measured: 2026-11-04
- Environment: Windows 11, connection attempts via `rasdial`
- Entries: 3 (807 / 868 / 809)

Article (with step-by-step checks, Japanese): https://vpnmania.tokyo/data/windows-vpn-error-codes/

## Data

| Code | Protocol | Tested condition | Observed result | Check first |
|---|---|---|---|---|
| 807 | PPTP | Server IP unreachable | Connection failed, error 807 | Reachability of the server IP and port |
| 868 | PPTP | Hostname does not exist | Connection failed, error 868 | Hostname spelling and DNS resolution |
| 809 | L2TP | Server IP unreachable | Connection failed, error 809 | Reachability of the server IP and port |

CSV: [`data/windows-vpn-error-codes.csv`](data/windows-vpn-error-codes.csv)

## Not included

- Error codes we have not reproduced (789 / 720 / 691 / 800 and others)
- Throughput or latency measurements
- Connection results from inside mainland China (not tested on local carriers)

We do not state behaviour for codes that are absent from this table. Entries are added when a test is completed.

## Usage

1. If you hit the same code, start with the "Check first" column.
2. Conditions change results — reproduce with the same protocol and server to compare.
3. Detailed troubleshooting steps live in the article.

## License

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When reusing it, link back to this repository or https://vpnmania.tokyo/.

## Other languages

- [日本語](README.md)
- [简体中文](README.zh-CN.md)
