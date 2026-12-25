# Synchronous FIFO – RTL-to-GDSII Implementation Flow

A **16-depth, 8-bit Synchronous FIFO** designed in Verilog and implemented through an ASIC RTL-to-GDSII physical design flow using Synopsys Design Compiler and Synopsys IC Compiler II (ICC2).

This project demonstrates RTL design, logic synthesis, floorplanning, power planning, placement, Clock Tree Synthesis (CTS), routing, and signoff.

---

## 1. Project Overview

A Synchronous FIFO (First-In First-Out) is a memory buffer in which read and write operations are controlled by the same clock.

Data is written into the FIFO in sequential order and read out in the same order.

The FIFO design includes:
- Write and read control logic
- FIFO memory array
- Read and write pointers
- Full and empty status flags
- Read and write error flags
- Pointer wrap-around logic

## 2. FIFO Specifications

| Parameter | Value |
|---|---|
| FIFO Type | Synchronous FIFO |
| Data Width | 8 bits |
| FIFO Depth | 16 locations |
| Pointer Width | 4 bits |
| Total Storage | 128 bits |
| Clock | Single clock |
| Reset | Synchronous, active-high |
| Memory Read | Synchronous |
| Memory Write | Synchronous |

**Storage calculation:**

Total Storage = FIFO Depth × Data Width

= 16 × 8 = **128 bits**

## 3. RTL Design Features

The FIFO RTL (`RTL/fifoo.v`) includes:

- **Write Pointer:** Tracks the memory location for the next write operation.
- **Read Pointer:** Tracks the memory location for the next read operation.
- **Full Flag:** Indicates when the FIFO cannot accept another write.
- **Empty Flag:** Indicates when the FIFO has no valid data to read.
- **Write Error Flag:** Indicates an attempted write when the FIFO is full.
- **Read Error Flag:** Indicates an attempted read when the FIFO is empty.
- **Pointer Wrap-Around:** Both pointers return to zero after reaching the last memory location.
- **Toggle Flags:** Help distinguish full and empty conditions when read and write pointers are equal.
- **Sequential Status Generation:** Uses next-pointer calculations to update full and empty flags.

## 4. Tools Used

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | RTL design |
| Synopsys Design Compiler | Logic synthesis |
| Synopsys ICC2 | Physical design implementation |
| TCL Scripting | Automation of design flow |
| Static Timing Analysis | Timing analysis |
| SDC | Timing constraints |

## 5. Repository Structure

## 5. Repository Structure

```text
Synchronous-FIFO-RTL-to-GDSII-Flow/
│
├── Images/
│   ├── floorplanning.png
│   ├── after floor plan utilization.png
│   ├── powerplanning.png
│   ├── after power planning.png
│   ├── placement.png
│   ├── CTS.png
│   ├── route.png
│   └── signoff.png
│
├── Outputs/
│   ├── fifoo_mapped.vg
│   └── fifoo_mapped.sdc
│
├── Reports/
│   ├── report_area.rpt
│   ├── report_constraints.rpt
│   ├── report_power.rpt
│   ├── report_qor.rpt
│   └── report_timing.rpt
│
├── RTL/
│   └── fifoo.v
│
├── Scripts/
│   ├── 01_setup.tcl
│   ├── 02_netlist_read.tcl
│   ├── 03_floorplan.tcl
│   ├── 04_power_planning.tcl
│   ├── 05_placement.tcl
│   ├── 06_clock.tcl
│   ├── 07_route.tcl
│   ├── 08_signoff_outputs.tcl
│   ├── dc.tcl
│   └── fifoo.sdc
│
└── README.md
```

## 6. ASIC RTL-to-GDSII Design Flow

The following flow represents the major implementation stages used in this project.

```mermaid
flowchart TD
    A["RTL Design (Verilog)"] --> B["Logic Synthesis"]
    B --> C["Gate-Level Netlist"]
    C --> D["Floorplanning"]
    D --> E["Power Planning"]
    E --> F["Placement"]
    F --> G["Clock Tree Synthesis (CTS)"]
    G --> H["Routing"]
    H --> I["Signoff"]
    I --> J["Reports and Implementation Outputs"]
```


## 7. Physical Design Implementation Stages

### 7.1 Floorplanning

Floorplanning defines the initial physical layout of the design, including the core and die area.

<p align="center">
  <img src="./Images/floorplanning.png" width="100%" alt="Floorplanning"/>
</p>

### 7.2 Floorplan Utilization

Floorplan utilization represents the amount of core area occupied by standard cells.

<p align="center">
  <img src="./Images/after%20floor%20plan%20utilization.png" width="100%" alt="Floorplan Utilization"/>
</p>

### 7.3 Power Planning

Power planning establishes the power distribution network to deliver power and ground to the design.

<p align="center">
  <img src="./Images/powerplanning.png" width="100%" alt="Power Planning"/>
</p>

### 7.4 After Power Planning

This stage shows the design after the power distribution network has been created.

<p align="center">
  <img src="./Images/after%20power%20planning.png" width="100%" alt="After Power Planning"/>
</p>

### 7.5 Placement

Placement determines the physical locations of standard cells within the core area.

<p align="center">
  <img src="./Images/placement.png" width="100%" alt="Placement"/>
</p>

### 7.6 Clock Tree Synthesis (CTS)

CTS builds the clock distribution network to deliver the clock signal to sequential elements while controlling clock skew.

<p align="center">
  <img src="./Images/CTS.png" width="100%" alt="Clock Tree Synthesis"/>
</p>

### 7.7 Routing

Routing connects the placed standard cells using metal interconnects according to the design connectivity.

<p align="center">
  <img src="./Images/route.png" width="100%" alt="Routing"/>
</p>

### 7.8 Signoff

Signoff involves checking the implemented design against relevant physical and timing requirements.

<p align="center">
  <img src="./Images/signoff.png" width="100%" alt="Signoff"/>
</p>

## 8. Reports Generated

The project includes the following reports:

| Report | Purpose |
|---|---|
| `report_area.rpt` | Provides information about cell area and design area |
| `report_timing.rpt` | Provides timing-path information |
| `report_power.rpt` | Provides power analysis information |
| `report_constraints.rpt` | Provides information about design constraints |
| `report_qor.rpt` | Provides Quality of Results information |

These reports help evaluate the synthesized and implemented design.

## 9. Outputs

The `Outputs/` directory contains:

**1. `fifoo_mapped.vg`**

Gate-level mapped netlist generated after logic synthesis. It represents the synthesized design using library cells.

**2. `fifoo_mapped.sdc`**

Synopsys Design Constraints file containing timing and design constraints used in the implementation flow.

## 10. How to Run

The project scripts are organized in the order of the physical design flow.

### Step 1: RTL Synthesis

Run the synthesis script using Synopsys Design Compiler:

```bash
dc_shell -f Scripts/dc.tcl
```

### Step 2: Physical Design

Open Synopsys ICC2 and execute the physical design scripts in sequence:

1. `01_setup.tcl`
2. `02_netlist_read.tcl`
3. `03_floorplan.tcl`
4. `04_power_planning.tcl`
5. `05_placement.tcl`
6. `06_clock.tcl`
7. `07_route.tcl`
8. `08_signoff_outputs.tcl`

### Step 3: Review Results

Review the generated reports and output files to analyze the implementation.

*Note: Tool installation, technology libraries, technology files, and design paths must be configured according to your EDA environment before running the scripts.*

## 11. Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing a synchronous FIFO using Verilog HDL.
- Understanding FIFO pointers, memory operations, and status flags.
- Performing RTL logic synthesis.
- Understanding the ASIC physical design flow.
- Working with floorplanning and power planning.
- Understanding standard-cell placement and CTS.
- Understanding routing and signoff.
- Analyzing area, timing, power, and QoR reports.
- Working with TCL scripts and SDC constraints.

## 12. Conclusion

This project demonstrates the RTL design of a synchronous FIFO and its implementation through major stages of the ASIC physical design flow.

It provided practical exposure to logic synthesis, physical implementation, timing constraints, and design reports using Synopsys EDA tools.

## 13. Author

**Tirth Bavaliya**

Electronics and Communication Engineering (ECE)

Interested in RTL Design | Design Verification | ASIC Design | VLSI
