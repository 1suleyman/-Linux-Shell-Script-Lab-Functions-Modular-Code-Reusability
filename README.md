# 🛠️ Linux Shell Script Lab – Functions, Modular Code & Reusability

In this lab, I learned how to **define, call, and structure Bash functions** to make scripts modular, readable, and reusable.
I inspected multiple broken scripts, corrected function syntax, removed duplication, and refactored larger scripts (like the calculator and rocket launcher) to use functions properly.

---

## 📋 Lab Overview

**Goal:**

* Understand how **functions** work in Bash
* Fix incorrect or broken function definitions
* Refactor scripts to remove repeated code
* Improve maintainability and readability through modular scripting

**Learning Outcomes:**

* Correctly define and call Bash functions
* Pass arguments into functions (e.g., `$1`)
* Return values using `echo` so they can be captured
* Identify syntax issues in scripts that use functions
* Refactor long scripts into clean, modular components

---

## 🛠 Step-by-Step Journey

---

### **Step 1 — Identify the Function Name in `create-directories.sh`**

Script path:
`/home/bob/create-directories.sh`

Inside the script, the function was named:

```
prepare-directory-structure
```

✅ Identified the function name successfully.

---

### **Step 2 — Fix Syntax Error in Function Definition**

The function definition was missing **parentheses**, which broke execution.

**Broken:**

```bash
prepare-directory-structure
{
```

**Fixed:**

```bash
prepare-directory-structure() {
```

Saved with:

```
:wq
```

✅ Function now loads and executes properly.

---

### **Step 3 — Fix Function Definition in a Second Script**

Another script also had a broken function definition.

**Issue:**
Double parentheses placed incorrectly and missing the `()` after function name.

**Fix:**
Corrected it to:

```bash
add() {
   # function logic
}
```

Saved with `:wq`.

✅ Script now behaves as expected.

---

### **Step 4 — Fix `sum.sh` to Properly Return Output**

Script path:
`/home/bob/sum.sh`

**Issue:**
The script calculated a result but never *echoed* it, so nothing was returned.

**Fix:**
Added:

```bash
echo $sample
```

Now the result can be stored, displayed, or piped.

✅ Script output works properly.

---

### **Step 5 — Identify Duplicate Code in `calculator.sh`**

Script path:
`/home/bob/calculator.sh`

The following lines were repeated many times (for Add, Subtract, Multiply, Divide):

```bash
read -p "Enter Number1: " number1
read -p "Enter Number2: " number2
```

❗ These two lines were duplicated in **8 places**.

---

### **Step 6 — Move Repeated Code Into a Function**

Created a new reusable function:

```bash
function read_numbers(){
  read -p "Enter Number1: " number1
  read -p "Enter Number2: " number2
}
```

Then replaced every duplicate block with:

```bash
read_numbers
```

**Refactored Script (clean, modular):**

```bash
#!/bin/bash

function read_numbers(){
  read -p "Enter Number1: " number1
  read -p "Enter Number2: " number2
}

while true
do
  echo "1. Add"
  echo "2. Subtract"
  echo "3. Multiply"
  echo "4. Divide"
  echo "5. Quit"

  read -p "Enter your choice: " choice

  case $choice in
    1) read_numbers; echo $(( $number1 + $number2 )) ;;
    2) read_numbers; echo $(( $number1 - $number2 )) ;;
    3) read_numbers; echo $(( $number1 * $number2 )) ;;
    4) read_numbers; echo $(( $number1 / $number2 )) ;;
    5) break ;;
  esac
done
```

✅ Script is now far cleaner and easier to maintain.

---

### **Step 7 — Refactor the Rocket Launch Script Using Functions**

Script path:
`/home/bob/create-and-launch-rocket`

All rocket-launching steps were moved into a function called:

```
launch_rocket
```

**Final Modular Script:**

```bash
function launch_rocket(){

  mission_name=$1

  mkdir $mission_name

  rocket-add $mission_name
  rocket-start-power $mission_name
  rocket-internal-power $mission_name
  rocket-start-sequence $mission_name
  rocket-start-engine $mission_name
  rocket-lift-off $mission_name

  rocket_status=$(rocket-status $mission_name)

  echo "The status of launch is $rocket_status"

  if [ $rocket_status = "launching" ]
  then
    sleep 2
    rocket_status=$(rocket-status $mission_name)
  fi

  if [ $rocket_status = "failed" ]
  then
    rocket-debug
    exit 1
  fi
}

launch_rocket $1
```

Now you can launch a rocket with:

```bash
bash create-and-launch-rocket.sh luna-mission
```

✅ The script is fully modular, more readable, and error-resistant.

---

## 🧠 Key Concepts Reinforced

| Concept                 | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| **Function definition** | `function_name() { … }` defines reusable logic           |
| **Calling functions**   | `function_name argument`                                 |
| **Passing arguments**   | Inside function, access with `$1`, `$2`, etc.            |
| **Returning values**    | Bash functions return data using `echo`                  |
| **Refactoring**         | Move repeated logic into a function to avoid duplication |
| **Modular scripting**   | Easier to maintain, extend, and troubleshoot             |

---

## 🧩 Common Mistakes Fixed

| Mistake                                    | Fix                                      |
| ------------------------------------------ | ---------------------------------------- |
| Missing parentheses in function definition | Add `()`                                 |
| Not echoing values                         | Add `echo` inside function               |
| Repeated code blocks                       | Replace with a function call             |
| Function name used without `()`            | Correct syntax `name() { }`              |
| Missing `exit` codes                       | Added proper handling for rocket failure |

---

## 💡 Notes / Tips

* Functions help avoid repetition and keep scripts clean.
* Always **echo** values inside functions if you need to capture them.
* Use meaningful function names (e.g., `launch_rocket`, `read_numbers`).
* Functions should do **ONE job** — single-responsibility principle.
* When scripts grow big, modular functions are essential for maintainability.

---

## ✅ Summary Commands

| Purpose                     | Command               |
| --------------------------- | --------------------- |
| Edit script                 | `vi script.sh`        |
| Save & exit                 | `:wq`                 |
| Make executable             | `chmod +x script.sh`  |
| Run script                  | `bash script.sh arg1` |
| Call function inside script | `function_name arg1`  |

---

### 🏁 End of Lab

Successfully completed a full functional scripting lab:
✅ Identified and fixed broken function definitions
✅ Refactored large scripts to use functions
✅ Cleaned up duplicated logic
✅ Created reusable, maintainable Bash components

This lab builds strong foundations in **DevOps scripting**, automation, and writing professional-grade shell scripts.
