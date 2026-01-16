# Welcome to the **model_output_archiver** Wiki

This project is designed to safely archive OGSTM model output data, including **AVE FREQuency 1, 2, and 3 model outputs**.

Before launching the archiving process, the job script **`job_archive`** must be edited to suit your system and requirements.

---

## 🗂️ Typical Workflow

The typical workflow is illustrated in the figure below:

![Workflow diagram](https://github.com/user-attachments/assets/7d1e0f29-c0dd-425f-9113-4bbf4a8ae51a)

---

## 📌 Purpose

The main objectives of **model_output_archiver** are:

- Organize and securely store OGSTM simulation output files 
- Prevent accidental data loss or file corruption.

The main types of supported output are:

- **AVE_FREQ_1** – high-frequency aggregated data  
- **AVE_FREQ_2** – medium-frequency aggregated data  
- **AVE_FREQ_3** – high-frequency aggregated data [OPTICS] 

---

## ⚙️ Usage

1. **Preparation:**  
   Clone the repo  end eventually switch the branch
   Edit the **`job_archive`** script
2. **Archiving:**  
   Run the **`job_archive`** script to archive files according to the standard structure.  
   The script handles:
   - File integrity checks
   - Automatic directory creation
   - Detailed logging of operations

3. **Verification:**  
   After archiving, check the logs to identify any errors or missing files.
   If no KO you can up to now manually delete your files 

---

## 📝 Important Notes
- **Before manually removing files**, it is recommended to check the number of files in the directory.  



---

## 🔗 Useful Links

 

