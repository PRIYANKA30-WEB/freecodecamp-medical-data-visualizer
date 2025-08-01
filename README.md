# freecodecamp-medical-data-visualizer

##  Dataset
  Features include:
  - `age`, `height`, `weight`, `ap_hi`, `ap_lo`, `cholesterol`, `gluc`, `smoke`, `alco`, `active`, `cardio`

##  Project Objectives

1. **Add 'overweight' column**  
   - Use BMI formula: `BMI = weight(kg) / (height(m)^2)`
   - Set `1` if BMI > 25, else `0`

2. **Normalize 'cholesterol' and 'gluc' columns**  
   - Value `1` → `0` (good)  
   - Values `2` or `3` → `1` (bad)

3. **Categorical Plot**  
   - Use `sns.catplot()` to show comparison of variables like `smoke`, `alco`, `active`, etc., split by `cardio`

4. **Heatmap**  
   - Clean data:
     - Keep rows with realistic blood pressure, height, and weight
   - Show correlation matrix with heatmap using `sns.heatmap()`

##  Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- NumPy

## How to Run

In your notebook or Python environment run as :
-draw_cat_plot()
-draw_heat_map()
