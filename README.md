# Task 5: Wireshark ICMP Capture

## Objective

Capture and verify four IPv4 ICMP echo requests and four matching echo replies for each of three targets using Kali Linux and Wireshark.

## Network configuration

- Kali Linux IP: `10.0.2.3`
- Default gateway: `10.0.2.1`
- Subnet: `10.0.2.0/24`
- Active interface: `eth0`
- Loopback interface: `lo`

## Capture procedure

Separate captures were taken for each target. The Google and gateway captures used `eth0`; the localhost capture used `lo`. The ping commands were:

```bash
ping -4 -c 4 google.com
ping -c 4 10.0.2.1
ping -c 4 127.0.0.1
```

The ICMP display filters `icmp.type == 8` and `icmp.type == 0` identify echo requests and replies respectively.

## Capture results

| Capture file | Target IP | Interface | Requests | Replies | Packet loss | Mean RTT (ms) |
|---|---|---|---:|---:|---:|---:|
| `google.pcapng` | `142.250.206.110` | `eth0` | 4 | 4 | 0% | 49.6957 |
| `gateway.pcapng` | `10.0.2.1` | `eth0` | 4 | 4 | 0% | 0.5085 |
| `localhost.pcapng` | `127.0.0.1` | `lo` | 4 | 4 | 0% | 0.0124 |

All three original capture files contain exactly eight packets each, with four matching request/reply pairs and no additional packets. RTT values were calculated from captured packet timestamps by matching ICMP identifiers and sequence numbers.

## Observations

- **Fastest:** Localhost, with an average RTT of 0.0124 ms. Traffic remained on the local loopback interface.
- **Gateway:** Average RTT of 0.5085 ms, reflecting communication with the local gateway.
- **Slowest:** Google, with an average RTT of 49.6957 ms, consistent with traffic travelling to an external network.
- **Failed targets:** None. All targets returned four replies with zero observed packet loss.

## Repository contents

- `google.pcapng`
- `gateway.pcapng`
- `localhost.pcapng`
- `README.md`
