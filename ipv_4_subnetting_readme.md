# IPv4 Subnetting Guide

A concise, step-by-step guide to understanding IPv4 addresses, subnetting, and IP address calculations.

---

## 1️⃣ What is an IP Address (IPv4)?

An **IPv4 address** is 32 bits, written as 4 numbers (octets):

```
192.168.1.10
```

- Each octet = 8 bits (range: 0–255)  
- Binary representation:

```
192 = 11000000
168 = 10101000
1   = 00000001
10  = 00001010
```

**Total:** 32 bits

---

## 2️⃣ Network vs Host

Every IP address has **two parts**:

```
[ NETWORK PART ][ HOST PART ]
```

Subnetting is simply deciding:

- How many bits are network?  
- How many bits are host?

---

## 3️⃣ CIDR Notation (`/24`, `/16`, etc.)

**CIDR (Classless Inter-Domain Routing)** tells you how many bits belong to the network.

Example:

```
192.168.1.0/24
```

- 24 bits = network  
- 8 bits = host  

Since IPv4 is 32 bits:

```
32 - 24 = 8 host bits
```

---

## 4️⃣ IP Address Counting

**Rule:**  
```
Number of IPs = 2^(number of host bits)
```

Example: `/24`  
- Host bits = 8  
- IPs = 2^8 = 256  

**⚠️ Usable IPs**  

Two IPs are reserved:  
1. **Network address** (all host bits = 0)  
2. **Broadcast address** (all host bits = 1)  

```
Usable IPs = 256 - 2 = 254
```

---

## 5️⃣ Common Subnets (Memorize This)

| CIDR | Host Bits | Total IPs | Usable |
|------|-----------|-----------|--------|
| /24  | 8         | 256       | 254    |
| /25  | 7         | 128       | 126    |
| /26  | 6         | 64        | 62     |
| /27  | 5         | 32        | 30     |
| /28  | 4         | 16        | 14     |
| /29  | 3         | 8         | 6      |
| /30  | 2         | 4         | 2      |
| /32  | 0         | 1         | 1      |

**Notes:**
- `/30` is common for point-to-point links  
- `/32` is used for loopback addresses

---

## 6️⃣ Subnet Mask (Human-Friendly View)

CIDR `/24` corresponds to:

```
255.255.255.0
```

Why?  

```
Binary: 11111111.11111111.11111111.00000000
```

- Each 255 = 8 network bits  
- Each 0 = 8 host bits  

---

## 7️⃣ Subnetting Example (Step by Step)

### Step 1: Start with a network

```
IP: 192.168.1.0/24
```

- /24 → 24 network bits, 8 host bits  
- Binary:

```
192.168.1.0 → 11000000.10101000.00000001.00000000
```

---

### Step 2: Borrow bits for subnets

To create more subnets, borrow bits from the **host portion**:

```
/24 → /25
```

- Network bits = 25  
- Host bits = 7  

**Why each extra bit doubles subnets:**  
- Each borrowed bit has 2 possible values: 0 or 1  
- Example:

| Subnet # | Network Address  | Binary (last octet) |
|-----------|----------------|-------------------|
| 1         | 192.168.1.0    | 00000000          |
| 2         | 192.168.1.128  | 10000000          |

- 1 borrowed bit → 2 subnets  
- 2 borrowed bits → 4 subnets, etc.

**Formula:**

```
Number of subnets = 2^(number of borrowed bits)
```

---

### Step 3: Enumerate subnets when borrowing 2 bits

| Subnet # | Subnet Bits (borrowed) | Host Bits | Full Last Octet Binary | Network Address |
| -------- | ---------------------- | --------- | ---------------------- | --------------- |
| 1        | 00                     | 000000    | 00000000               | 192.168.1.0     |
| 2        | 01                     | 000000    | 01000000               | 192.168.1.64    |
| 3        | 10                     | 000000    | 10000000               | 192.168.1.128   |
| 4        | 11                     | 000000    | 11000000               | 192.168.1.192   |


✅ Each extra bit **doubles** the number of subnets.

---

## 8️⃣ Finding the Jump Size (Fast Trick)

```
Jump size = 256 − subnet mask value
```

Example: `/26`  
Subnet mask: 255.255.255.192  
Jump size: 256 - 192 = 64

**Subnet start addresses:** 0, 64, 128, 192

---

## 9️⃣ Quickly Identify a Subnet

**Question:** Which subnet does `192.168.1.130/26` belong to?

- Jump size = 64  
- Subnets:

```
0–63
64–127
128–191 ← HERE
192–255
```

**Answer:** Network = `192.168.1.128`

---

## 🔟 Why Subnetting Exists

Subnetting helps:

- Reduce broadcast traffic  
- Improve security isolation  
- Efficiently use IP space  
- Design scalable networks (AWS, Kubernetes, VPCs)

**Example:**  
- Kubernetes nodes in one subnet  
- Load balancers in another  
- Databases isolated

---

## 🧠 Mental Model

Think of IPs as **apartment buildings**:

- Network = building address  
- Hosts = apartments  
- Subnet mask = how many floors belong to the building

