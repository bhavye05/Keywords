
# OOPs-KEYWORDS

Computers may look like magic boxes, but at their core they’re just really good at three main things:

1. Computation – crunching numbers and running instructions

2. Storage – keeping data safe and accessible

3. Networking – connecting to other systems and sharing data

This document is a walk-through of the major components, technologies, and terms that keep modern computing running.

# 🖥 Computation

The “brains” of the machine. It’s where all the thinking, processing, and number crunching happens.

CPU – Central Processing Unit

Think of the CPU as the orchestra conductor — it doesn’t just do the work, it coordinates who does what and when.

1. Fetch – gets the next instruction from memory

2. Decode – figures out what needs to be done

3. Execute – carries out the action

Inside, it has:

1. ALU – does the math and logic

2. CU – manages data flow and control

3. Registers – lightning-fast mini storage right inside the chip

4. GPU – Graphics Processing Unit

Originally made for gaming visuals, GPUs now handle heavy data tasks like AI and simulations.

5. Integrated GPUs – built into the CPU (good for everyday stuff)

6. Dedicated GPUs – separate cards with their own memory (NVIDIA GeForce, AMD Radeon)

7. DPU – Data Processing Unit

A specialist chip for moving, encrypting, compressing, and managing data.Example: NVIDIA BlueField helps data centers move huge amounts of data without bogging down the CPU.

8. TPU – Tensor Processing Unit

Google’s custom-built chip for AI and machine learning. It’s designed for the kind of math neural networks do best (lots of matrix operations).

9. NPU – Neural Processing Unit

These chips do AI work efficiently and without draining power — perfect for phones, laptops, and small smart devices.

10. APU – Accelerated Processing Unit

AMD’s combo chip that packs both CPU and GPU cores in one piece of silicon. It’s like getting general computing and graphics power in one neat package.

11. IPU – Intelligence Processing Unit

Built for AI workloads that require huge parallel processing. Used in research, advanced robotics, and data-heavy AI training.

# ⚙ Processor Architectures

Not all processors speak the same “language.”

1. CISC – Complex Instruction Set Computer (Intel x86, AMD Ryzen)

2. RISC – Reduced Instruction Set Computer (ARM, RISC-V)

3. ASIC – Application-Specific Integrated Circuit (custom chips like Bitcoin miners or Google TPU)

# 🖥 Operating Systems (OS)

The OS is the control center that manages apps, hardware, memory, and storage. Without it, your computer is just an expensive brick.

Examples: Windows, macOS, Linux, Android, iOS.

# 💾 Storage

Primary Storage – short-term, fast memory directly accessed by the CPU:

1. RAM – for running programs

2. ROM – permanent instructions (firmware)

3. Cache – ultra-fast for frequently used data

4. Registers – inside the CPU itself

5. Secondary Storage – long-term, bigger, and slower:

HDDs, SSDs, tapes, optical discs

Flash drives, SD cards

Cloud storage (Google Drive, Dropbox, OneDrive)

# 🌐 Networking

1. ISP – Internet Service Provider

Your gateway to the internet. In India: JioFiber, Airtel Xstream, BSNL. Globally: Comcast, AT&T, Verizon.

2. IP – Internet Protocol

The addressing system for the internet. IPv4 is the old standard (limited addresses), IPv6 is the newer one (practically unlimited).

Standards

Rules so devices from different makers can talk to each other. Examples:

1. IEEE 802.3 – Ethernet

2. IEEE 802.11 – Wi-Fi

3. HTTP/HTTPS – web traffic

4. APIPA – Automatic Private IP Addressing

If your system can’t get an IP from DHCP, it gives itself one for local network use. No internet access though.

# 🕸 Types of Networks

1. LAN – Local Area Network (home, office)

2. MAN – Metropolitan Area Network (city or large campus)

3. WAN – Wide Area Network (spans countries or the whole world; the internet is the biggest WAN)

# 🌍 Internet vs Intranet

Internet – Public, global, open to all.

Intranet – Private network inside an organization.

# 🔌 NIC & Smart NIC

NIC – A network card that connects your device to the network (wired or wireless).

Smart NIC – A NIC with its own processing power, able to handle things like encryption or firewall rules before the data even reaches your CPU.

Tech that often goes with Smart NICs:

1. DPDK (Data Plane Development Kit) – Lets network apps move data super fast by bypassing slow kernel networking stacks.

2. SR-IOV (Single Root I/O Virtualization) – Splits one physical NIC into multiple virtual ones so VMs can talk to it directly without extra overhead.

# 📡 OSI Layers

Seven steps to get data from one computer to another:

1. Physical – cables, signals

2. Data Link – MAC addresses, switches

3. Network – IP addresses, routing

4. Transport – TCP/UDP for reliable delivery

5. Session – managing connections

6. Presentation – encoding, encryption

7. Application – where user-facing services live (HTTP, SMTP, DNS)

# 🧩 User Space vs Kernel Space

User Space – where your apps live; limited access to hardware.

Kernel Space – the OS core with full control; crashes here can take down the whole system.

# 🚀 Extra Bits Worth Knowing

Virtualization & Containers – Run multiple OS or isolated app environments on one machine (VMware, Docker).

Cloud Computing Models – IaaS, PaaS, SaaS.

Edge Computing – Puts processing near the data source to cut latency.

Future Tech – Quantum computing, photonic processors, AI chips everywhere.

