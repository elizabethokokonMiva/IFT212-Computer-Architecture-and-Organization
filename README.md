# IFT212 – Computer Architecture and Organization Lab Assessment

**Student Name:** Elizabeth Okokon  
**Course Code:** IFT212  
**Course Title:** Computer Architecture and Organization  
**Lab Assessment**

---

# Assessment 1: Sequential Execution Cycle

## Question 1: Sequential Execution Table

| Cycle | Fetch | Decode | Execute | Memory | Write Back |
|------:|:-----:|:------:|:-------:|:------:|:----------:|
|1|I1|-|-|-|-|
|2|-|I1|-|-|-|
|3|-|-|I1|-|-|
|4|-|-|-|I1|-|
|5|-|-|-|-|I1|
|6|I2|-|-|-|-|
|7|-|I2|-|-|-|
|8|-|-|I2|-|-|
|9|-|-|-|I2|-|
|10|-|-|-|-|I2|
|11|I3|-|-|-|-|
|12|-|I3|-|-|-|
|13|-|-|I3|-|-|
|14|-|-|-|I3|-|
|15|-|-|-|-|I3|
|16|I4|-|-|-|-|
|17|-|I4|-|-|-|
|18|-|-|I4|-|-|
|19|-|-|-|I4|-|
|20|-|-|-|-|I4|
|21|I5|-|-|-|-|
|22|-|I5|-|-|-|
|23|-|-|I5|-|-|
|24|-|-|-|I5|-|
|25|-|-|-|-|I5|
|26|I6|-|-|-|-|
|27|-|I6|-|-|-|
|28|-|-|I6|-|-|
|29|-|-|-|I6|-|
|30|-|-|-|-|I6|

---

## Question 2

Total Cycles

```
6 Instructions × 5 Cycles = 30 Cycles
```

**Answer:** 30 Cycles

---

## Question 3

Final Register Values

| Register | Value |
|----------|------:|
|R1|10|
|R2|20|
|R3|30|
|R4|20|
|R5|20|

---

## Question 4

Final Memory Value

```
Memory[100] = 20
```

---

## Question 5

CPI

```
CPI = Total Cycles / Total Instructions

= 30 / 6

= 5
```

---

# Assessment 2: Pipeline Diagram Construction

## Question 1

| Cycle | Fetch | Decode | Execute | Memory | Write Back |
|------:|:-----:|:------:|:-------:|:------:|:----------:|
|1|I1|-|-|-|-|
|2|I2|I1|-|-|-|
|3|I3|I2|I1|-|-|
|4|I4|I3|I2|I1|-|
|5|-|I4|I3|I2|I1|
|6|-|-|I4|I3|I2|
|7|-|-|-|I4|I3|
|8|-|-|-|-|I4|

---

## Question 2

```
Cycles = N + 4

= 4 + 4

= 8 Cycles
```

---

## Question 3

For a five-stage pipeline,

```
Total Cycles = N + 4
```

where **N** is the number of instructions.

---

## Question 4

Pipeline activity during Cycle 4

| Stage | Instruction |
|--------|-------------|
|Fetch|I4|
|Decode|I3|
|Execute|I2|
|Memory|I1|
|Write Back|-|

---

# Assessment 3: Pipeline Speedup

## Question 1

| Program | Instructions | Pipelined Cycles |
|----------|-------------:|-----------------:|
|D|20|24|
|E|100|104|

---

## Question 2

| Program | Sequential | Pipelined | Speedup |
|----------|-----------:|----------:|---------:|
|A|20|8|2.50|
|B|40|12|3.33|
|C|60|16|3.75|
|D|100|24|4.17|
|E|500|104|4.81|

---

## Question 3

### a)

The speedup increases as the number of instructions increases because the pipeline becomes more efficiently utilized.

### b)

The theoretical maximum speedup for a five-stage pipeline is

```
5×
```

because five instructions can be processed simultaneously after the pipeline is filled.

### c)

Program A contains only four instructions, so the pipeline overhead reduces the achievable speedup.

### d)

```
Speedup = 500 / 104

= 4.81
```

---

# Assessment 4: Data Hazard Identification

## Question 1

### Sequence 1

```
I1: ADD R1,R2,R3
I2: SUB R4,R1,R5
I3: ADD R6,R4,R7
```

Hazards

- I2 depends on R1 from I1
- I3 depends on R4 from I2

---

### Sequence 2

```
I1: LOADI R1,10
I2: LOADI R2,20
I3: ADD R3,R1,R2
I4: STORE R3,100
I5: LOAD R4,100
```

Hazards

- I3 depends on R1
- I3 depends on R2
- I4 depends on R3

---

### Sequence 3

```
I1: LOADI R1,5
I2: ADD R2,R1,R3
I3: SUB R4,R2,R1
I4: ADD R5,R4,R6
```

Hazards

- I2 depends on R1
- I3 depends on R2
- I4 depends on R4

---

## Question 2

| Hazard Location | Stall Cycles |
|-----------------|-------------:|
|EX|2|
|MEM|1|
|WB|0|

---

## Question 3

```
Three hazards × Two cycles

= 6 Stall Cycles
```

---

## Question 4

Registers are

- Read during **Decode (ID)**
- Written during **Write Back (WB)**

---

# Assessment 5: Hazard Detection Logic

## Question 1

```text
function detect_raw_hazard(decoded_instr)

    src_regs = []

    if decoded_instr.src1 exists
        add src1 to src_regs

    if decoded_instr.src2 exists
        add src2 to src_regs

    if ID_EX.destination is in src_regs
        return TRUE

    if EX_MEM.destination is in src_regs
        return TRUE

    if MEM_WB.destination is in src_regs
        return TRUE

    return FALSE
```

---

## Question 2

### Pipeline State

| Stage | Instruction | Destination |
|--------|-------------|-------------|
|IF/ID|ADD R5,R1,R2|R5|
|ID/EX|SUB R4,R3,R1|R4|
|EX/MEM|LOADI R1,10|R1|
|MEM/WB|ADD R2,R6,R7|R2|

---

### Source Registers

```
R1
R2
```

---

### Hazard Detection

| Stage | Destination | Hazard |
|--------|-------------|--------|
|EX|R4|No|
|MEM|R1|Yes|
|WB|R2|Yes|

---

### Result

```
Hazard Detected: YES
```

Registers causing the hazard

```
R1
R2
```

---

## Question 3

When a hazard is detected

- Stall the pipeline
- Insert one bubble (NOP)
- Continue execution after the dependency is resolved

---

## Question 4

Checking only the EX stage is insufficient because hazards may also exist in the MEM and WB stages. All relevant pipeline stages should be checked to prevent incorrect execution.

---

# Conclusion

This laboratory assessment demonstrates the principles of sequential execution, pipelining, pipeline performance, data hazards, and hazard detection in a five-stage processor. The results show that pipelining significantly improves processor performance while hazard detection mechanisms ensure correct program execution by preventing data conflicts.
