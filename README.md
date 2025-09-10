# 📊 SMART Phones Dataset – Data Quality & Tidiness Report

This repository contains a dataset of mobile phone specifications with the following columns:

`model | price | rating | sim | processor | ram | battery | display | camera | card | os`

---

## 🔎 Data Quality Issues (per column)

### **model**
- Inconsistent brand names (e.g., *OPPO* vs *Oppo*).  
- Row 756 contains *iPod* (not a phone).  

### **price**
- Contains unnecessary symbols (`₹`) and commas.  
- Unrealistic value for *Namotel* phone → `₹99`.  
- Data type stored as string instead of numeric.  

### **rating**
- Missing values.  
- Incorrect datatype (string instead of numeric).  

### **sim**
- Contains multiple attributes (5G, NFC, IR Blaster) in a single column → should be split.  

### **processor**
- Incorrect values for some Samsung phones (rows: 642, 647, 649, 659, 667, 701, 750, 759, 819, 859, 883, 884, 919, 927, 929, 932, 1002).  
- Needs separation into **Processor Name / Cores / CPU Speed**.  

### **ram**
- Stores both RAM and ROM together → should be split into two columns.  

### **battery**
- Incorrect values in rows: 113, 151, 309, 365, 378, 441, 450, 553, 584, 610, 613, 630, 642, 647, 649, 659, 667, 701, 750, 756, 759, 764, 819, 855, 859, 884, 915, 916, 927, 929, 932, 990, 1002.  
- Should be split into **Capacity** and **Fast Charging Availability**.  

### **display**
- Missing frequency values.  
- Incorrect values in rows: 378, 441, 450, 553, 584, 610, 613, 630, 642, 647, 649, 659, 667, 701, 750, 759, 764, 819, 859, 884, 915, 916, 927, 929, 932, 990, 1002.  
- Should be split into **Size / Resolution Width / Resolution Height / Frequency**.  

### **camera**
- Uses words (*Dual, Triple, Quad*) instead of numeric values.  
- Front and rear cameras separated by `&`.  
- Problematic rows: 100, 113, 151, 157, 161, 238, 273, 308, 309, 323, 324, 365, 367, 378, 394, 441, 450, 484, 506, 534, 553, 571, 572, 575, 584, 610, 613, 615, 630, 642, 647, 649, 659, 667, 684, 687, 705, 711, 723, 728, 750, 756, 759, 764, 792, 819, 846, 854, 855, 858, 883, 884, 896, 915, 916, 927, 929, 932, 945, 956, 990, 995, 1002, 1016.  
- Needs separation into **Front Camera** and **Rear Camera**.  

### **card**
- Sometimes contains unrelated info (OS, camera).  
- Should be split into **Supported / Extended Upto**.  

### **os**
- Sometimes includes Bluetooth or FM Radio info.  
- Some rows contain OS version names (e.g., *Lollipop*) → should be standardized.  
- Incorrect rows: 324, 378.  
- Missing values in some rows.  

---

## 📐 Tidiness Issues

- **sim** → split into `has_5G`, `has_NFC`, `has_IR_Blaster`.  
- **ram** → split into `RAM`, `ROM`.  
- **processor** → split into `Processor Name`, `Cores`, `CPU Speed`.  
- **battery** → split into `Capacity`, `Fast Charging`.  
- **display** → split into `Size`, `Resolution Width`, `Resolution Height`, `Frequency`.  
- **camera** → split into `Front Camera`, `Rear Camera`.  
- **card** → split into `Supported`, `Extended Upto`.  

---

## ✅ Next Steps
1. Clean and standardize text fields (`model`, `os`, `camera`).  
2. Convert `price` and `rating` to numeric datatypes.  
3. Handle missing values.  
4. Restructure columns for tidiness.  
5. Validate flagged rows for correctness.  

---

## 📂 Repository Structure
- `smartphones.csv` → Raw dataset  
- `README.md` → Data quality & tidiness assessment (this file)  
- `data_cleaning_smartphone_data.ipynb` → To be generated after data cleaning  
