# Garment Production: A Reproducible Data Workflow

## Project description

This project is a reproducible data workflow in a Jupyter Notebook. It loads, cleans, explores and visualizes production data from a garment factory, and asks what distinguishes the teams that reach their productivity target. It is designed as a foundation for future machine learning projects.

## Dataset

[Productivity Prediction of Garment Employees](https://archive.ics.uci.edu/dataset/597/productivity+prediction+of+garment+employees) (UCI Machine Learning Repository, CC BY 4.0). The file is included as `garments_worker_productivity.csv`.

## How to run the project

You need Git and Python 3.12 or higher.

1. Clone the repository:

   ```bash
   git clone https://github.com/zanardiluca1994-jpg/ai-programming-foundations-project.git
   cd ai-programming-foundations-project
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate         # Windows
   source .venv/bin/activate      # macOS or Linux
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook data_workflow.ipynb
   ```

5. Choose **Run > Run All Cells**. All cells should run without errors.

`requirements.txt` was created with `pip freeze > requirements.txt`.