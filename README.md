# Telemetry Data Format Converter

## 📌 Overview
This project converts telemetry data from two different JSON formats into a unified format.

The solution includes:
- Conversion from Format 1
- Conversion from Format 2
- Timestamp conversion (ISO 8601 to Unix epoch milliseconds)
- Automated unit tests using Python's `unittest`

## 📂 Files

- `main.py` – Conversion logic and unit tests
- `data-1.json` – Sample telemetry data (Format 1)
- `data-2.json` – Sample telemetry data (Format 2)
- `data-result.json` – Expected unified output

## 🛠 Technologies

- Python 3
- JSON
- datetime
- unittest

## ▶️ Run the Project

```bash
python3 main.py
```

## ✅ Output

```
...
----------------------------------------------------------------------
Ran 3 tests in 0.001s

OK
```

## 📖 Learning Outcomes

- JSON parsing
- Data transformation
- Timestamp conversion
- Unit testing
- Python dictionaries and functions