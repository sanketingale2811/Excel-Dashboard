<div align="center">

# 📊 Employee HR Analytics Dashboard (FY 2024–25)
### Sunrise Technologies Pvt Ltd — Interactive Excel MIS & Workforce Report

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/HR_Analytics-MIS_Report-FF6F00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

> [!NOTE]
> **Project Summary:** Ek full-year (FY 2024–25) dynamic HR analytics dashboard jo employee salary, branch-wise performance, experience levels, aur department distribution ko track karne ke liye banaya gaya hai.

---

## 🖼️ Visual Preview (Dashboard & Raw Data)

| 📊 Interactive Executive Dashboard | 🗂️ Raw Employee HR Dataset |
| :---: | :---: |
| ![Dashboard Preview](Dashboard-Screenshort.png) | ![Raw Data Preview](Row-Data.png) |
| *Dark-themed MIS dashboard with dynamic Department slicers* | *Structured FY 2024–25 HR master data (`Sunrise Technologies Pvt Ltd`)* |

---

## 📈 Dashboard Visuals & KPI Breakdown

| Chart / Component | Visualization Type | Key Business Insight |
| :--- | :--- | :--- |
| **Branch Report** | Line Chart with Markers | Aurangabad, Kolhapur, Mumbai, Nagpur, Nashik, Navi Mumbai, Pune aur Thane branches ka comparative performance trend. |
| **Department Report** | Clustered Column Chart | Admin, Customer Support, Finance, HR, IT, Marketing, Operations aur Sales departments ka headcount/metric breakdown. |
| **High Experience Employees** | Ranked Bar Chart | Senior employees ka experience ranking (top experienced talent identification ke liye). |
| **Performance Rating Report** | Column Chart | Workforce distribution across *Excellent, Good, Average, Below Average,* aur *Poor* ratings. |
| **Department Slicer** | Interactive Filter Panel | Ek click mein kisi bhi specific department ka poora dashboard dynamically filter karne ke liye. |

---

## 🗃️ Dataset Architecture (`Employee Data` Sheet)

| Column Name | Data Type | Description / Example |
| :--- | :--- | :--- |
| `Sr No` | Integer | Sequential record number (`1, 2, 3...`) |
| `Emp ID` | String | Unique Employee Identifier (`EMP-2001`, `EMP-2002`) |
| `Employee Name` | Text | Full name of the employee |
| `Department` | Category | `Marketing`, `HR`, `Customer Support`, `Operations`, `Sales`, `Finance`, `IT`, `Admin` |
| `Branch` | Location | `Mumbai`, `Navi Mumbai`, `Pune`, `Thane`, `Nagpur`, `Nashik`, `Kolhapur`, `Aurangabad` |
| `Designation` | Text | Role title (`Marketing Manager`, `HR Head`, `Sales Manager`, `CMO`, etc.) |
| `Salary (₹)` | Currency | Monthly/Annual compensation in INR (`₹25,000` – `₹85,000+`) |
| `Performance Rating` | Category | `Excellent`, `Good`, `Average`, `Below Average`, `Poor` |
| `Joining Month` | Date/Month | Month of onboarding (`Apr` onwards for FY 2024–25) |
| `Years of Experience` | Integer | Total work experience in years (`0` to `17+` years) |
| `Gender` | Category | `Male` / `Female` |
| `Employment Type` | Category | `Permanent`, `Contractual`, `Intern` |

---

## 📁 Repository Structure

| File Name | Format | Purpose |
| :--- | :--- | :--- |
| `Excel-Dashboard.xlsx` | Excel Workbook | Main working file containing `Employee Data`, `MIS` Pivot tables, aur final Dashboard. |
| `Dashboard-Screenshort.png` | PNG Image | Final visual screenshot of the interactive Excel dashboard. |
| `Row-Data.png` | PNG Image | Preview screenshot of the formatted raw HR dataset. |
| `README.md` | Markdown | GitHub project documentation. |

---

<details>
<summary><b>⚙️ How to Use This Dashboard Locally (Click to Expand)</b></summary>

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
