# RAMDE Project — Assignment 5: SysML Modeling of a Water Distiller Report

## 🧭 Introduction

The objective of this assignment is to use **Papyrus** to create a **SysML model** for a **Water Distiller System**.  
This work uses **Papyrus version 2023-06** and **SysML 1.6**.  

In the **Problem Domain**, the **Stakeholder Needs** are analyzed and refined using SysML modeling elements.  
Initially, the system is analyzed from a **Black-Box perspective**, focusing on the system’s interaction with its environment without knowing its internal structure.  
Then, a **White-Box analysis** is performed to conduct a **functional breakdown** of the system.  
Once both analyses are complete, the system’s functions are decomposed to identify **functional blocks** (logical subsystems).  

The **Solution Domain** focuses on the system as an engineering design — defining how the system meets requirements through structure, requirements traceability, and behavioral modeling.

---

## 👨‍💻 Author

- **Henrique Teixeira - 1200883**

**Instituto Superior de Engenharia do Porto (ISEP), Portugal**  
*Master’s Degree in Critical Computing Systems Engineering*

📧 Email: [henriqueteixeira227@gmail.com]  
🔗 LinkedIn: [https://www.linkedin.com/in/henrique-teixeira-032562261](https://www.linkedin.com/in/henrique-teixeira-032562261)

---

## 💡 Problem Description

The goal of this project is to design a **low-cost, functional, and portable water distiller** that is simple to use and easy to assemble.  
The design is based on the schematic presented below:

![Scheme](screenshots2/esquema.png)

---

## 📋 Water Distiller Requirements

- The water distiller must be **low-cost** and **easy to produce**.  
- It must provide **intuitive and simple operation**.  
- It must use a **solar panel** as its main power source, while maintaining the option to connect to the **electric grid** if available.  
- The **water source** must be **locally available** but **polluted water**.  
- It must include a **storage tank** for the distilled water.  
- It must feature an **emergency stop button**.  
- It must include a **simple display** to inform the operator about the process and operational status.  
- Any **excess energy** generated must be stored in a **battery**.

---

## ⚫ Black-Box Analysis

These requirements are demonstrated in the following table describing the **Black-Box** system:

![Scheme](screenshots/image1.png)

Next, we capture the **system context and interactions**, represented in the following diagram:

![Scheme](screenshots/image2.png)

The next diagram illustrates the **Measures of Effectiveness (MOEs)** — quantitative metrics used to evaluate the success of the system.  
In this project, the MOEs include **weight** (important for portability), **storage tank volume** (for distilled water capacity), and **energy consumption** (critical in low-resource environments).  
These are represented in the chart below:

![Scheme](screenshots/image3.png)

---

## ⚪ White-Box Analysis

The **White-Box** analysis consists of three diagrams, each focusing on different system perspectives:

1. **Functional Analysis (Activity Diagram)**  
   Located in the *Functional Analysis* package, this diagram represents the activity of **distilling water**, divided by system components.  
   Although **Cooling** is a necessary process, it is omitted for simplicity, as this project focuses on a minimal-cost solution.  
   ![Scheme](screenshots2/distill_water.png)

2. **Logical Architecture (Interfaces Diagram)**  
   This diagram defines the interfaces used in the system, such as **Water**, **Energy**, and **I/O**, and relates them to the **Distiller Control Unit**, which monitors and regulates process parameters.  
   ![Scheme](screenshots2/distiller_interfaces.png)

3. **Subsystem Interaction Diagram**  
   Also within the *Logical Architecture* package, this diagram ensures the distillation process is efficient and automated, integrating multiple subsystems and their interconnections.  
   ![Scheme](screenshots2/distiller_control_subsystems.png)

---

## 🧩 Solution Domain

The **Solution Domain** refers to the **real implementation** of the system — all elements that make up the final design addressing the specified requirements.

The first step is to define the **System Requirements**:

![Scheme](screenshots/image4.png)

Once the requirements are defined, a **traceability table** is created to map **System Requirements** to **Stakeholder Needs**, as shown below:

![Scheme](screenshots/image5.png)  
![Scheme](screenshots/image6.png)  
![Scheme](screenshots/image7.png)

Next, the **High-Level Solution Architecture** is modeled, capturing all subsystems that compose the complete water distiller system:
- Boiling System  
- Steam Collection System  
- Separation of Impurities System  
- Condensation System  
- Distilled Water Collection System  
- User Interface (UI) System  

Each subsystem’s **inputs (left side)** and **outputs (right side)** are defined in the following diagram:

![Scheme](screenshots/image8.png)

A second diagram relates the **High-Level Architecture** with the **Logical Architecture**, connecting each subsystem to its corresponding action:

![Scheme](screenshots/image9.png)

Finally, a **State Machine Diagram** is modeled to represent the operational behavior of the system:

![Scheme](screenshots/image10.png)

---

## ⚙️ Water Distiller Configuration

This section focuses on the **quantitative parameters** of the system.  
Each subsystem is assigned a specific **weight**, and all are summed to calculate the **total system mass**:

![Scheme](screenshots/image11.png)

Then, the total weight is compared to the **system requirement** to ensure compliance:

![Scheme](screenshots/image12.png)

---

## 🔁 Alternative Implementations

For the **Black-Box**, alternative **Measures of Effectiveness (MOEs)** could include the **chemical composition of the distilled water** compared to safe consumption standards.  
Although representing this in SysML diagrams is complex, it would be essential in a real product validation context.

In the **White-Box**, further enhancements could include:
- Adding a **pre-filtration process** to remove solid impurities before distillation.  
- Including a **chemical treatment process** for improved purification.  
- Implementing a **cooling subsystem** post-boiling to accelerate condensation.  
- Integrating **safety mechanisms**, such as overheat alarms or automatic shutdowns.

In the **Water Distiller Configuration**, additional improvements could involve:
- Calculating and validating **storage tank volume**.  
- Computing **energy consumption** for both the **Boiling** and **UI systems**.  
- Measuring **physical dimensions** to ensure compliance with portability and size requirements.

---

## 🧠 Summary

This assignment applies **Model-Based Systems Engineering (MBSE)** using **SysML 1.6 in Papyrus** to design a **low-cost, solar-powered water distillation system**.  
By modeling both **Problem** and **Solution Domains**, the work demonstrates the power of SysML in connecting **stakeholder needs**, **requirements**, **architecture**, and **behavioral design**.  

The final model provides a clear, traceable, and functional representation of a sustainable water distillation system — bridging conceptual design and practical engineering realization.

---
