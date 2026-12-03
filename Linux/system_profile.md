
# System Profile and Binary Number Representation

## 1. System Specifications

The following specifications were collected from my MacBook Air using macOS system administration commands.

| Component | Specification |
|---|---|
| Laptop Model | MacBook Air |
| CPU Model | Apple M5 |
| Number of CPU Cores | 10 (4 Super Cores + 6 Efficiency Cores) |
| Total RAM | 16 GB |
| Memory Availability | 80% system-wide free percentage (memory_pressure) |
| Primary Storage | 500.28 GB |
| Storage Type | Apple NVMe SSD |
| File System | APFS |
| Operating System | macOS 26.6 |
| Kernel Version | Darwin 25.6.0 |
| System Architecture | ARM64 |

### Commands Used

- `system_profiler SPHardwareDataType` - CPU and hardware details.
- `sysctl -n hw.ncpu` - Number of CPU cores.
- `sysctl -n hw.memsize` - Total physical memory in bytes.
- `vm_stat` - Virtual memory statistics.
- `memory_pressure` - System-wide memory availability.
- `system_profiler SPNVMeDataType` - SSD information.
- `sw_vers` - Operating system version.
- `uname -a` - Kernel and architecture information.

Note: The information above was collected on macOS. macOS equivalents were used instead of Linux-specific commands.

## 2. Binary Number Representation

### A. Decimal to Binary Conversion

Convert decimal number 75 into binary.

Repeated division by 2:

| Division | Quotient | Remainder |
|---|---|---|
| 75 / 2 | 37 | 1 |
| 37 / 2 | 18 | 1 |
| 18 / 2 | 9 | 0 |
| 9 / 2 | 4 | 1 |
| 4 / 2 | 2 | 0 |
| 2 / 2 | 1 | 0 |
| 1 / 2 | 0 | 1 |

Reading the remainders from bottom to top:

**75 (Decimal) = 1001011 (Binary)**

### B. Binary to Decimal Conversion

Convert binary number 110101 into decimal.

Using positional weights:

110101 (Binary)

= 1 x 2^5 + 1 x 2^4 + 0 x 2^3 + 1 x 2^2 + 0 x 2^1 + 1 x 2^0

= 32 + 16 + 0 + 4 + 0 + 1

= **53 (Decimal)**

### C. Why Computers Use Binary

Computers use binary internally because digital electronic circuits can reliably represent two states, ON (1) and OFF (0), making binary a simple and dependable way to process and store information.

