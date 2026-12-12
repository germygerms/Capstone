## Step-by-Step Installation and Execution Instructions

1. Unzip Capstone-working_branch.zip to a local folder (such as your Desktop or Documents directory). Confirm the 
extracted Capstone-working_branch folder contains notebook.ipynb, requirements.txt, and the Data folder containing Loan_Default.csv. <br><br>

2. Open a Terminal in the Project Folder. Open Command Prompt or PowerShell (Windows) or Terminal (macOS/Linux) and navigate into the extracted project directory:
<br>

``` bash
cd path/to/Capstone-working_branch
```

3. Create and Activate a Virtual Environment Windows (PowerShell/CMD): <br>

``` bash
Python -m venv venv
venv\Scripts\activate
```

macOS / Linux:

    python3 -m venv venv
    source venv/bin/activate


4. Install all required libraries using the included requirements file:
    
``` bash
pip install -r requirements.txt
```

5. Start JupyterLab from the same terminal window: <br>
    
``` bash
jupyter lab
```

Your default web browser will open automatically. In the left file sidebar, double-click notebook.ipynb to open it.



6. Run the Notebook and Launch the Gradio Interface:
- From the top menu bar, select Run -> Run All Cells (or Kernel -> Restart Kernel and Run All Cells).
- Allow all cells to finish executing. Data preprocessing, SMOTE resampling, Random Forest training, and global SHAP plotting will run automatically and may take 1 to 3 minutes depending on hardware.
- Scroll to the final cell of the notebook. The interactive Gradio web interface will render directly inside the notebook output, along with a local URL (typically http://127.0.0.1:7860) that can be clicked to open the dashboard in a full browser tab.

<br>

7. Enter an applicant's financial profile into the form fields (or use the pre-filled sample values for quick testing) and click Submit.