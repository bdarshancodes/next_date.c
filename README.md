# Next Date Calculator in C

This program takes a date (in **DD-MM-YYYY** format) as input and calculates the **next date** considering:

* Leap years
* Months with 30 and 31 days
* February (28 or 29 days depending on leap year)

It also validates invalid dates like **31-02-2020**.

---

## Features

* Input validation (checks if entered date is valid).
* Correct handling of leap years.
* Prints the next date in both numeric and month-name format (e.g., `01-03-2024` and `Next date is - 1-March-2024`).

---

## Example

### Input:

```
please enter the date in DD-MM-YYYY format
28-02-2024
```

### Output:

```
28-2-2024
1-3-2024
Next date is - 1-March-2024
```

---

## Compilation and Run

```bash
gcc next_date.c -o next_date
./next_date
```

---
 bdarshancodes

codes)
