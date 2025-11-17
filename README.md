Here is a **clean, professional, and beginner-friendly README.md** for your Hospital Filtering C Program.
You can paste this directly into a `README.md` file.

---

# 🏥 Hospital Finder – C Program

A simple yet powerful C program that helps users filter and view hospitals based on **type**, **minimum rating**, and **maximum price per day**. The output is color-coded for easy readability, and hospitals are automatically sorted based on rating and price.

---

## ⭐ Features

* 🔍 **Filter hospitals** by:

  * Hospital Type
  * Minimum Rating
  * Maximum Price per Day

* 🎨 **Color-coded ratings:**

  * 🟣 **Magenta** – Excellent (4.8+)
  * 🟢 **Green** – Very Good (4.5–4.7)
  * 🟡 **Yellow** – Good (4.0–4.4)
  * 🔴 **Red** – Below Average (<4.0)

* 📌 **Sorting included:**

  * Sorts hospitals by **rating (high → low)**
  * If ratings match, sorts by **price (low → high)**

* 👨‍💻 **Case-insensitive input** for hospital type

* 🏥 Contains a predefined list of **20 real hospitals**

---

## 📂 Project Structure

```
Hospital Finder/
│
├── hospital.c       # Main C program
└── README.md        # Project documentation
```

---

## 🚀 How It Works

1. The program asks the user for:

   * Hospital Type (e.g., MultiSpecialty, Cardiac, Orthopedic, Maternity)
   * Minimum Rating (e.g., 4.5)
   * Maximum Price Per Day (e.g., 250)

2. It then:

   * Sorts the hospitals automatically
   * Filters them based on the user’s criteria
   * Displays results with color-coded ratings

---

## 🖥️ Example Input

```
Enter hospital type: orthopedic
Enter minimum rating: 4.5
Enter maximum price per day: 250
```

---

## 🏁 Example Output (Colorized)

```
Name: VIROC Hospital
Type: Orthopedic
Rating: 4.80
Price per day: Rs. 250.00
```

```
Name: Naisarg Ortho Hospital
Type: Orthopedic
Rating: 4.80
Price per day: Rs. 250.00
```

---

## ⚙️ Compilation & Execution

### **Compile**

```sh
gcc hospital.c -o hospital
```

### **Run**

```sh
./hospital
```

---

## 📜 Code Highlights

### ✔️ Color Output

Uses ANSI escape codes to display ratings in color.

### ✔️ Sorting

Uses `qsort()` to sort hospitals based on rating and price.

### ✔️ Case-insensitive Matching

The `toLower()` function ensures smooth input matching.

---

## 🧠 Future Enhancements (Optional)

* Add distance or location-based filtering
* Take input from a CSV file instead of hardcoded data
* Add GUI (using GTK or Qt)
* Export results to a file
* Add multiple sorting modes (Price/Rating/Alphabetical)

---

## 👨‍💻 Author

Mrunal Joshi
Project created for learning **C programming**, **sorting algorithms**, and **data filtering**.
