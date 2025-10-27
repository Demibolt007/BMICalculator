# BMI Calculator (Metric)

A simple and personalized **Body Mass Index (BMI) Calculator** built in Python.  
This program helps users determine their BMI, understand their weight category, and receive feedback based on the **World Health Organization (WHO)** classification standards.

---

## Description
The **BMI Calculator (Metric)** allows users to input their name, age, weight (in kilograms), and height (in centimeters) to calculate their Body Mass Index (BMI).  
It then classifies the result into one of six WHO standard categories — from *Underweight* to *Morbidly Obese* — and provides personalized feedback for each range.  

This project was built as a beginner-friendly Python application that demonstrates:
- Input handling
- Conditional statements
- Arithmetic operations
- Clean and user-friendly console formatting

---

## Features
- Accepts user details (name, age, weight, height)
- Calculates BMI using the metric system formula  
  `BMI = (weight / height²) * 10000`
- Classifies BMI using WHO standards  
- Provides tailored feedback messages  
- Displays a full reference table for BMI ranges  
- Handles invalid or zero input gracefully  
- Simple and easy-to-understand output layout  

---

## Sample Output
```bash
======================================================
         Welcome to Your Personal BMI Checker
======================================================
Enter your name: Demi
Enter your age: 26
Enter your weight (kg): 70
Enter your height (cm): 174

------------------------------------------------------
Name: Demi
Age: 26
BMI: 22.9
Category: Normal Weight
------------------------------------------------------
Feedback: Great job! Maintain your current routine of a balanced diet and regular exercise.
------------------------------------------------------

BMI Classification (WHO Standards)
------------------------------------------------------
Range (BMI)      | Category          | Health Risk
------------------------------------------------------
Below 18.5       | Underweight       | Minimal
18.5 - 24.9      | Normal Weight     | Minimal
25.0 - 29.9      | Overweight        | Increased
30.0 - 34.9      | Obese             | High
35.0 - 39.9      | Severely Obese    | Very High
40.0 and above   | Morbidly Obese    | Extremely High
------------------------------------------------------
Thank you for using the BMI Calculator!
======================================================

```

---

## How to Run
### Prerequisites
- Python 3.7 or higher installed on your system

### Steps
1. Clone this repository:
   ```bash
   git clone https://github.com/Demibolt007/BMICalculator.git
2. Navigate into the project folder:
   ```bash
   cd BMI-Calculator
3. Run the script:
   ```bash
   python bmi_calculator.py

---

## Author
Oluwademilade Adeniyi
