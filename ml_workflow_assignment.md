Task 1
Label Column:
repeat_purchase_flag
Justification:
This column represents the target variable we are trying to predict (whether a customer makes a repeat purchase within 30 days), so it is the label.
Data Leakage Column:
discount_used_on_repeat_order
Justification:
This column contains information about the repeat purchase itself, which happens after the prediction point, so including it would leak future information into the model.
Task 2
Step 1: Exploratory Data Analysis (EDA)
Before training any model, it is important to understand the data distribution, detect missing values, identify outliers, and observe relationships between variables, which helps in making better modeling decisions.
Step 2: Data Preprocessing & Feature Engineering
This step includes handling missing values, scaling features, and selecting relevant variables, ensuring the data is clean and properly formatted so the model can
