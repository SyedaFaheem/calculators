# 370Spring19sfaheemunnisa

---

# 💰 Tip Calculator App (Android)

## 📌 Overview

This project is a simple **Android Tip Calculator application** that calculates tip amounts and total cost per person based on a given bill. The app supports multiple tip percentages and ensures input validation for a smooth user experience.

---

## 🎯 Features

* Input check amount and number of people
* Calculate tips for:

  * 15%
  * 20%
  * 25%
* Compute total amount per person
* Round results to the nearest integer
* Input validation with error messages using Toast notifications

---

## 📱 Functionality

The app performs the following steps:

1. Accepts:

   * Total check amount
   * Number of people splitting the bill
2. Calculates:

   * Tip amount for each percentage
   * Total amount per person
3. Displays:

   * Tip values
   * Final split amount per person
4. Handles invalid input:

   * Empty fields
   * Negative values

---

## 🧱 UI Components (Required IDs)

The following widget IDs are used for testing and functionality:

* `checkAmountValue`
* `partySizeValue`
* `buttonCompute`
* `fifteenPercentTipValue`
* `twentyPercentTipValue`
* `twentyfivePercentTipValue`
* `fifteenPercentTotalValue`
* `twentyPercentTotalValue`
* `twentyfivePercentTotalValue`

---

## 🛠️ Technologies Used

* Java
* Android SDK
* XML (UI Design)
* Android Studio

---

## 📂 Project Structure

```
Assignment4/
└── TipCalculator/
    ├── app/
    ├── src/
    ├── res/
    └── AndroidManifest.xml
```

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone <your-repo-link>
```

2. Open the project in **Android Studio**

3. Build and run the app on:

   * Emulator
   * Physical Android device

---

## 📖 Usage

1. Enter the check amount
2. Enter number of people
3. Click **Compute**
4. View tip and total per person

---

## ⚠️ Input Validation

* Displays a Toast message for:

  * Empty inputs
  * Invalid or negative values



