# RAMDE — Assignment 1.1: State Machine Modeling Report

## 🧭 Introduction

From theory, we know there are two common approaches to modeling **state machines**: the **Moore** and **Mealy** machines.  
Although both define systems whose outputs depend on inputs and internal states, they differ in how and when those outputs are generated.

---

## 👨‍💻 Author

- **Henrique Teixeira - 1200883**

**Instituto Superior de Engenharia do Porto (ISEP), Portugal**  
*Master’s Degree in Critical Computing Systems Engineering*

📧 Email: [henriqueteixeira227@gmail.com]  
🔗 LinkedIn: [https://www.linkedin.com/in/henrique-teixeira-032562261](https://www.linkedin.com/in/henrique-teixeira-032562261)

--- 

### Moore Machine
- The output depends **only on the current state**.  
- The output value is a function of the current state, changing only on **clock edges** when state transitions occur.  
- Moore machines typically require **more logic** to decode outputs, which can lead to **greater circuit delays**.  
- They usually react **one clock cycle later** to input changes.

### Mealy Machine
- The output depends on **both the current state and the current input**.  
- They generally require **fewer states** than Moore machines.  
- The output value is computed **during transitions**, depending on both the current state and input logic.  
- Mealy machines respond **faster** to inputs, usually within the **same clock cycle**.

These differences make Moore and Mealy models suitable for distinct system design trade-offs — between simplicity, responsiveness, and logical complexity.

---

## 💡 Problem Description

In this assignment, the objective is to explore the design of **Moore and Mealy state machines** for a **light switch control system**.  
The implementation focuses on understanding how each modeling approach behaves in terms of logic flow, responsiveness, and design complexity.

---

## 📋 Assignment Requirements

The following tasks were proposed for this assignment:

1. **Base the solution** on the theoretical foundation described in:  
   [Itemis Yakindu State Machine Documentation](https://www.itemis.com/en/yakindu/state-machine/documentation/user-guide/overview_what_are_state_machines?hsLang=de)
2. **Create a metamodel** for the Moore machine.  
3. **Create a metamodel** for the Mealy machine.  
4. **Use both metamodels** to design and implement corresponding state machine models.  
5. **Analyze and document** the differences between the two approaches in structure and behavior.

---

## ⚙️ Alternative Implementation

To extend the experiment and further apply state machine design principles, an **alternative scenario** was developed — a **two-floor elevator system**.  
The elevator operates between the **ground floor** and the **first floor**, and its behavior was modeled using both **Moore** and **Mealy** approaches.

Each **state** and **transition** represents the logical operations required to control elevator movement, ensuring **safe and efficient operation**.  
This alternative model provides a more complex and realistic application of state machine concepts, reinforcing the understanding of both design methodologies.

---

## 🧩 Summary

This assignment demonstrates the practical differences between **Moore** and **Mealy** state machines by modeling both a **light switch** and a **two-floor elevator system**.  
Through this comparative analysis, we highlight how the **dependence of outputs**—on states or inputs—directly affects system performance, complexity, and timing response.

---
