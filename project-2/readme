# TCP 4-Way Handshake (Connection Termination) Analysis

A packet-level analysis of a standard **TCP 4-Way Handshake** (`FIN` → `ACK` → `FIN` → `ACK`) captured and isolated using Wireshark. This repository demonstrates how TCP gracefully closes a full-duplex connection so both endpoints finish sending remaining data before releasing resources.

---

## 📋 Overview

Unlike the 3-way handshake used to establish a connection, TCP requires **four packets** to terminate one cleanly. Because TCP connections are full-duplex (data flows independently in both directions), each side must shut down its own transmit channel independently.

### Packet Flow Summary

| Step | Packet | Direction | TCP Flags | Description |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `FIN` | Client → Server | `[FIN, ACK]` | Client initiates connection close; has no more data to send. |
| **2** | `ACK` | Server → Client | `[ACK]` | Server acknowledges the client's `FIN` (`Ack = Seq + 1`). Client enters `FIN_WAIT_2`; Server enters `CLOSE_WAIT`. |
| **3** | `FIN` | Server → Client | `[FIN, ACK]` | Server finishes sending any remaining data and closes its side of the connection. |
| **4** | `ACK` | Client → Server | `[ACK]` | Client acknowledges the server's `FIN` (`Ack = Seq + 1`) and enters `TIME_WAIT` before closing completely. |

---

## 🔍 Wireshark Capture Details

* **Capture Tool:** Wireshark
* **Capture File:** `captures/tcp_4way_handshake.pcapng` *(update filename to match yours)*
* **Display Filters Used:**
  ```text
  tcp.flags.fin == 1 || (tcp.stream eq <STREAM_ID> && tcp.flags.ack == 1)
  ```
* **Protocol Stack:** Ethernet II / IPv4 / TCP

---

## 📊 Key Observations

1. **Sequence & Acknowledgment Increments:** Even though `FIN` packets carry `0` bytes of application payload (`Len=0`), the `FIN` flag consumes **1 sequence number**, causing the receiving host to increment its `Ack` number by `1`.
2. **Half-Close State:** Between Packet 2 and Packet 3, the connection is half-closed—the client can no longer send data, while the server can still transmit pending data before sending its own `FIN`.
3. **Graceful Termination vs. Reset:** No `[RST]` flags are present, confirming a normal, application-driven teardown rather than an abrupt drop.

---

## 🛠️ How to Reproduce

1. Start a capture in **Wireshark** on your active network interface.
2. Generate and close a short TCP session from your terminal:
   ```bash
   curl -I http://example.com
   ```
3. Filter for `FIN` packets in Wireshark:
   ```text
   tcp.flags.fin == 1
   ```
4. Right-click a matching packet and select **Follow → TCP Stream** to view the complete session, then scroll to the final four packets.
5. Mark (`Ctrl + M`) the four teardown packets (`FIN, ACK`, `ACK`, `FIN, ACK`, `ACK`) and export via **File → Export Specified Packets → Marked packets only**.

---

