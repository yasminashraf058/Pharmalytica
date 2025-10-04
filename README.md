# Pharmalytica – Semantic Model & Power BI Project

This repository contains all the resources required to run the Pharmalytica project:

- *SQL Server Database Backup* (Pharmalytica.bak)
- *SSAS Tabular Semantic Model* (Model.bim + supporting files)
- *Power BI Report* (Pharmalytica.pbix)

---

## 🚀 How to Set Up the Project

### 1. Restore the Database
1. Open *SQL Server Management Studio (SSMS)*.  
2. Right-click on *Databases* > *Restore Database*.  
3. Select the provided file Pharmalytica.bak.  
4. Use the default database name: *Pharmalytica*.  

---

### 2. Open the SSAS Tabular Model
1. Open Pharmalytica.sln (or .smproj) in *Visual Studio*.  
2. In *Data Sources*, edit the connection string if needed:  
   - Example: localhost\SQLEXPRESS  
   - Or your own SQL Server instance name.  
3. Deploy the model to your local SSAS server.  

---

### 3. Open the Power BI Report
1. Launch *Power BI Desktop*.  
2. Open Pharmalytica.pbix.  
3. If prompted, update the data source settings:  
   - Server: localhost (or your SQL instance)  
   - Database: Pharmalytica  
4. Ensure the connection mode is *DirectQuery*.  

---

## 📝 Notes
- Make sure SQL Server and Analysis Services are installed locally.  
- Use the provided database backup to ensure compatibility.  
- If you face connection issues, check the server name and update it in both SSAS and Power BI.  

---

## 📧 Contact
For any issues or questions regarding this project, please open an *Issue* in this repository.