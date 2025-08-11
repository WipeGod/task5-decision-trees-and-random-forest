# Task 5: Decision Trees & Random Forests

##  Objective
This project demonstrates the use of **Decision Trees** and **Random Forests** for classification using the **Heart Disease Dataset**.  
We compare model performance, visualize the decision tree, and analyze feature importances.

---

##  Dataset
- **Name:** Heart Disease Dataset (`heart.csv`)
- **Target Variable:** `target` (1 = Disease, 0 = No Disease)
- **Features:** Various health metrics (age, cholesterol, blood pressure, etc.)

---

## ⚙ Steps Performed
1. **Load & Explore Dataset**  
   Used Pandas to load and check data.

2. **Train/Test Split**  
   Split dataset into 80% training and 20% testing sets.

3. **Decision Tree Classifier**  
   - Limited `max_depth` to prevent overfitting.
   - Visualized tree using Matplotlib.

4. **Random Forest Classifier**  
   - Trained with 100 trees.
   - Compared accuracy to Decision Tree.
   - Analyzed **feature importances**.

5. **Evaluation**  
   - Accuracy Score
   - Confusion Matrix
   - Classification Report
   - Cross-validation score

---

##  Results
- **Decision Tree Accuracy:** ~XX%  
- **Random Forest Accuracy:** ~YY%  
- Random Forest generally performed better and was less prone to overfitting.

