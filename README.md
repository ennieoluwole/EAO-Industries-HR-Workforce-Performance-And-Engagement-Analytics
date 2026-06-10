# HR Analytics: Workforce Performance & Engagement Case Study
##**An End-to-End Analytics Suite & Executive Review for EAO Industries**

---

## 📌 Project Overview & The Business Case
This project addresses critical operational challenges for EAO Industries, a multinational organization experiencing significant difficulties monitoring employee performance, workforce engagement, satisfaction levels and training effectiveness across departments. 

Acting as a Lead Business Analyst, I executed comprehensive data engineering and developed **three interactive Excel dashboards** to eliminate corporate blind spots[cite: 1]. The ultimate goal of this analysis is to empower the HR management team with data-driven insights to improve workforce productivity, optimize employee development, and enhance overall organizational performance[cite: 1].

---

## 📊 The 3 Interactive Analytical Dashboards

### 1. Workforce Overview Dashboard
* **Objective:** Focuses on workforce distribution and employee demographics across the organization to help management understand employee structure, gender diversity, department size, and workforce composition[cite: 1].
* **KPI Cards Included:** Total Employees (2,845), Average Employee Age (49), Male Employees (1,257), Female Employees (1,588), and Average Tenure (5 years).
* **Visualizations:** Employee Count by Department, Gender Distribution, Employee Count by Business Unit, and Workforce Distribution by Age Group[cite: 1].
* **Interactivity:** Department Slicer[cite: 1].
![Workforce Overview Dashboard](HRD%20i%20copy.jpg)

### 2. Employee Performance & Engagement Dashboard
* **Objective:** Focuses on employee performance, engagement, satisfaction, and work-life balance to identify high-performing departments, employee morale levels, and areas requiring targeted HR attention[cite: 1].
* **KPI Cards Included:** Average Engagement Score (2.9), Average Satisfaction Score (3.0), Average Work-Life Balance Score (3), Average Employee Rating (3.0), and Top Performers Count (346).
* **Visualizations:** Performance Score by Department, Engagement Level Distribution, Satisfaction Score by Division, and Top Performing Departments[cite: 1].
* **Interactivity:** Business Unit Slicer[cite: 1].
![Employee Performance & Engagement Dashboard](HRD%20ii%20copy.jpg)

### 3. Training & HR Investment Dashboard
* **Objective:** Analyzes employee training activities and HR investments to evaluate training participation, organizational costs, and the overall structural effectiveness of workforce development programs[cite: 1].
* **KPI Cards Included:** Total Training Cost ($1,591,149), Total Training Programs (5), Training Completion Rate (25.91%), Average Training Duration (3.0), and Successful Training Count (737)[cite: 1].
* **Visualizations:** Training Program Attendance, Training Cost by Department, Training Outcome Analysis, and Training Type Performance[cite: 1].
* **Interactivity:** Training Program Name Slicer[cite: 1].
![Training & HR Investment Dashboard](HRD%20iii%20copy.jpg)

---

## 🛠️ Technical Framework & Features Demonstrated

### 1. Data Cleaning & Preparation Pipeline
Before conducting any analysis, the raw HR dataset was rigorously processed to ensure absolute data hygiene and integrity[cite: 1]:
* **Duplicate Removal:** Audited unique `Employee ID` records to locate and remove duplicate rows[cite: 1].
* **Data Type Standardization:** Converted text/inconsistent dates into proper **Short Date Format** across the `StartDate`, `Training Date`, `Survey Date`, and `DOB` columns[cite: 1].
* **Handling Missing Values:** Screened for blank or missing entries and cleaned key records to safeguard metric accuracy[cite: 1].

### 2. Advanced Data Engineering (Calculated Columns)
Leveraged logical, statistical, and date-based Excel formulas to engineer critical business dimensions required for deep-dive analysis[cite: 1]:
* `Age Group` & `Tenure` (Essential for succession planning and demographic trends)[cite: 1].
* `Engagement Level` & `Satisfaction Level` (For cultural health and workplace diagnostics)[cite: 1].
* `Performance Category` & `Training Efficiency` (For validating training budget impact)[cite: 1].

### 3. Analytical Engine & Executive UI Design
* **Pivot Tables & Pivot Charts:** Built structured underlying analytical summary modules to drive all charts dynamically[cite: 1].
* **Conditional Formatting:** Applied targeted visualization rules to instantly highlight anomalies, high performers, and low satisfaction thresholds[cite: 1].
* **Dynamic Interactivity:** Connected cross-functional **Slicers** (*Department*, *Business Unit*, and *Training Program*) to give stakeholders full drill-down control over the dashboards[cite: 1].

---

## 📈 Strategic Insights & Recommendations
![Insights & Recommendations](insigh.png)

### 🚨 Critical Operational Threats Identified
* **High Risk of Institutional Knowledge Loss:** The Production department accounts for a staggering **67% of the total workforce (1,910 employees)**. Compounding this risk, **24% of the entire organization (672 employees) sits in the 66+ age bracket**, meaning nearly a quarter of the company is approaching retirement. 
* **Insufficient Talent Pipeline:** The crucial entry-level cohort (ages 17-25) represents a tiny **11% (306 employees)**, which is mathematically inadequate to backfill impending senior departures.
* **The Engagement Crisis:** A worrying **42% of employees fall into the low-engagement category**, while only 20% report high engagement. This directly ties into flat-lined Work-Life Balance scores averaging 3.0 on a 5-point scale.
* **Capital Leakage in Training:** Despite investing **$1,591,149** across 5 training programs, only **50.8% of programs achieved successful outcomes** (Completed + Passed). A massive **49.2% resulted in failed or incomplete attempts**, signaling a significant gap in program relevance or employee motivation.

### 💡 Data-Driven Recommendations
1. **Aggressive Succession Planning:** Shift hiring strategies to expand the **17-25 age cohort** and establish formal mentorship frameworks to capture institutional knowledge from the 66+ demographic before they exit.
2. **Targeted Workplace Wellness:** Implement flexible work arrangements and targeted culture initiatives within low-scoring divisions to improve the critical 3.0 Work-Life Balance baseline and reverse the 42% low-engagement trend.
3. **Audit Training ROI:** Audit all 5 active training programs to identify the specific structural barriers causing a 49.2% failure/incomplete rate, ensuring future training investments translate directly to performance metrics.

---

## 📂 Expected Project Deliverables[cite: 1]
* **Cleaned Dataset:** Fully prepped and verified source data[cite: 1].
* **3 Interactive Excel Dashboards:** Complete with KPI Cards and cross-functional slicers[cite: 1].
* **Executive Review Documentation:** Business insights and recommendations mapped directly to organizational KPIs[cite: 1].
