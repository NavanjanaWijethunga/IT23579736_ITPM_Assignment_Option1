# IT23579736 – IT3040 Assignment 1

##  Project Title
Automated Testing for Singlish to Sinhala Transliteration System

##  Repository
git remote add origin https://github.com/NavanjanaWijethunga/IT23579736_ITPM_Assignment_Option1.git

---

##  Project Structure

IT3040_Assignment_1/

- test_automation.py           → Playwright automation script  
- IT23579736_Assignment1 (5).xlsx → Excel file with test cases & results  
- IT23579736_requirements.txt             → Python dependencies  
- IT23579736_README.md                    → Project documentation  

---

##  Technologies Used

- Python  
- Playwright (UI Automation)  
- OpenPyXL (Excel handling)

---

##  How to Run the Project

1. Open terminal inside project folder  

2. Install dependencies  
   pip install -r requirements.txt  
   playwright install  

3. Run the automation script  
   py -3.12 test_automation\test_automation.py --excel "test_automation/IT23579736_Assignment1.xlsx" --url "https://www.pixelssuite.com/chat-translator" 

---

##  Output

- Results are automatically written to the Excel file  
- Columns updated:
  - Actual output  
  - Status (PASS / FAIL)  

---

##  Test Case Details

- Total Test Cases: 50+  
- Test Type: Negative Testing  

### Covered Scenarios:
- Mixed language inputs (Singlish + English)  
- Spelling variations  
- Emojis & symbols  
- Real-world scenarios (banking, travel, apps)  
- System-related messages (errors, logs)  
- Numeric and date inputs  

---

##  Important Notes

- This system uses strict comparison  
- Even small differences in Sinhala output (spacing, formatting, spelling) will result in FAIL  
- Some failures are expected due to:
  - Transliteration inconsistencies  
  - Mixed language complexity  
  - UI timing delays  

---

##  Student Information

- Student ID: IT23579736
- Module: IT3040  
- Assignment: Assignment 1 (Option 1)  

---

##  Final Status

✔ Automation script working  
✔ Excel-based validation completed  
✔ Test coverage includes multiple edge cases  

---

##  Submission Notes

- Virtual environment (venv) is excluded from submission  
- All required files are included  
- Project is fully runnable using requirements.txt  

---
