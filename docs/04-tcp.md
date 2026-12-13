# 4. TCP Deep Dive

## TCP service
TCP provides a reliable, ordered byte stream. It does not preserve application write/message boundaries: three writes may be read in different groupings. Applications need framing (length prefix, delimiter, etc.) when message boundaries matter.

TCP includes connection state, sequencing, acknowledgements, retransmission, flow control and congestion control. A TCP ACK does not mean the application committed a database transaction; it acknowledges transport-layer receipt.

## Connection tuple and handshake
A TCP flow is identified by source IP/port, destination IP/port and protocol.

```text
Client                         Server
  | -------- SYN, seq=x -------> |
  | <--- SYN-ACK, seq=y, ack=x+1 |
  | -------- ACK, ack=y+1 ------>|
```

The handshake synchronizes initial sequence numbers and negotiates options such as MSS, window scaling, SACK and timestamps. A listening socket differs from an established connection.

## Sequence and ACK arithmetic
Sequence numbers count bytes. If a segment starts at 5000 and carries 500 bytes, next cumulative ACK is 5500. SYN and FIN each consume one sequence number. ACK generally means "next byte expected." SACK reports non-contiguous received blocks to improve recovery.

## Flow control vs congestion control
- `rwnd`: receiver-advertised receive window; protects receiver buffers.
- `cwnd`: sender congestion window; limits injection into the network based on congestion signals.
Simplified in-flight bound: `in-flight data <= min(rwnd, cwnd)`.

Zero-window advertisement means receiver currently cannot accept more data; TCP uses persist probing to detect window updates.

## Loss and congestion
TCP detects loss using duplicate ACK/SACK patterns and retransmission timeout (RTO). Fast retransmit can recover before RTO. Retransmissions consume capacity and add delay. Congestion control may reduce `cwnd`, lowering throughput. Loss is not always congestion: wireless interference, faulty links and routing changes can also cause loss.

Algorithms vary (Reno, CUBIC, BBR). Slow start grows rapidly; congestion avoidance grows more cautiously; congestion signals trigger reduction/recovery behavior.

## Teardown
FIN closes one direction gracefully; TCP is full duplex, so each direction can close independently. RST aborts or rejects a connection.

Commands:
- Windows: `netstat -ano -p tcp`, `Get-Process -Id <PID>`
- Linux: `ss -lntp`, `ss -tn`, `ss -ti`
Wireshark filters: `tcp`, `tcp.flags.syn == 1`, `tcp.flags.reset == 1`, `tcp.analysis.retransmission`, `tcp.analysis.duplicate_ack`.

## Review
1. Seq 12000 plus 800 bytes gives what next ACK?
2. Difference between `rwnd` and `cwnd`?
3. Why can packet loss reduce TCP throughput?

## Read the handshake instead of memorizing the flags

In a loopback course capture, the client sent SYN at sequence `723069521`; the server replied with SYN+ACK at `922364489` and acknowledged `723069522`. The client's third message acknowledged `922364490`. The directions have independent sequence spaces. Wireshark often displays relative numbers beginning at zero; `tcpdump -S` displays absolute TCP sequence numbers.

Worked byte example: receiver expects 5501. Payload 5501–6000 is missing, but payload 6001–6500 arrives. The cumulative ACK stays at **5501**; if SACK was negotiated, an ACK can describe the higher received range as `[6001,6501)`. When 5501–6000 arrives and the higher data is still buffered, the cumulative ACK can jump to **6501**. A pure ACK consumes no sequence number. The ACK tells you what the receiving TCP stack got, not whether Express processed it.

## Distinguish three reasons the sender may slow down

| Evidence | Likely constraint | Next check |
|---|---|---|
| Receive window near zero | Receiver isn't freeing receive buffer fast enough | Receiver application read rate; window-update and probe packets |
| Retransmissions with in-flight data and delayed ACK progress | Loss, congestion, reordering or delayed feedback | Both directions, timestamps and capture vantage point; inspect congestion state with `ss -ti` locally |
| Neither window full, data trickles | Application is not supplying data or another bottleneck limits it | Application production rate, disk/CPU and request timing |

Example: `rwnd=32 KiB`, `cwnd=12 KiB`, 8 KiB already in flight. The simplified remaining send allowance is 4 KiB. The effective limit changes as ACKs arrive and the windows move. The classic duplicate-ACK example illustrates fast retransmit, not a promise that every stack waits for exactly three duplicate ACKs. ACK-driven loss recovery and timers depend on the implementation and negotiation.

## Course capture: apparent oversized segments

The lab showed repeated payload starting at sequence `3010425435`. The cumulative ACK later advanced from `3010425435` to `3010448603`, a gain of **23,168 bytes**. One host-side capture record showed payload length 10,136 (7 × 1,448), while repeats at the same sequence started with 1,448 bytes. The handshake advertised MSS 1,460. Segmentation/coalescing offloads and capture location can explain apparent large chunks; 10,136 in a host trace is not evidence of a 10 KB Ethernet frame traversing the wire. TCP options can also reduce actual data bytes per segment compared with base-header MSS arithmetic.

**Teardown recall:** FIN says “I have no more bytes to send” in one direction. Both directions may close at different times. TIME_WAIT helps a normally closing endpoint handle delayed segments and retransmitted final FINs without confusing a new connection.
