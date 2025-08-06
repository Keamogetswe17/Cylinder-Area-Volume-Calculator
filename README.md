# Cylinder-Area-Volume-Calculator
This is a Java console application that calculates the **area** or **volume** of a cylinder based


The program:
- Accepts height and radius of a cylinder
- Asks the user whether to calculate **Area (A/a)** or **Volume (V/v)**
- Performs the calculation using formulas
- Displays the result

---

## 🛠 Technologies Used

- Java
- `Scanner` (user input)
- `Math.PI` (π constant)
- `DecimalFormat` (can be added to round outputs)
- `do-while` loop
- `switch-case` logic

---

## 📐 Formulas Used

- **Volume** of a cylinder:  
  \[
  V = \pi \times r^2 \times h
  \]

- **Surface Area** of a cylinder:  
  \[
  A = 2\pi r^2 + 2\pi rh
  \]

---

## 💡 How It Works

1. User inputs:
   - Height of the cylinder
   - Radius of the base
   - Choice of calculation: Area (`A`/`a`) or Volume (`V`/`v`)
2. The program calculates and displays the result.
3. It repeats until a key other than `A/a` or `V/v` is entered.

---

## 📦 How to Run

1. Save the file as `CylinderShape.java`
2. Compile:
   ```bash
   javac CylinderShape.java
