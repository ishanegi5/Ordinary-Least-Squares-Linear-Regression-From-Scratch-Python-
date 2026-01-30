# 📘 Ordinary Least Squares Linear Regression — From Scratch

This repository contains a complete implementation of **Linear Regression using the Ordinary Least Squares (OLS)** method, written entirely from scratch in Python—without using `sklearn`'s linear regression model.

The notebook walks through:
- Understanding the OLS formula  
- Building a custom Linear Regression class (`My_linear_regression`)  
- Deriving slope (m) and intercept (b) manually  
- Predicting values  
- Comparing with sklearn's implementation  
- Testing the model on sample data  

---

## 🚀 Features
- Pure Python + NumPy (no ML libraries used)
- Custom `fit()` method that calculates:
  - Slope **m**
  - Intercept **b**
- Custom `predict()` method
- Works on 1D linear datasets
- Clean, step-by-step mathematical explanation
- Error-free implementation
- Beginner-friendly guide to understanding Linear Regression math

---

## 📂 File Structure
ordinary_least_square_method_linear_regression.ipynb
README.md

---

## 📌 How It Works

The model calculates:

### 🔹 Slope (m)
\[
m = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}
\]

### 🔹 Intercept (b)
\[
b = \bar{y} - m \cdot \bar{x}
\]

### 🔹 Prediction
\[
\hat{y} = mx + b
\]

These are applied exactly in the custom class.

---

## 🧠 Code Snippet (Class Implementation)

```python
class My_linear_regression():
    def __init__(self):
        self.m = None
        self.b = None

    def fit(self, x_train, y_train):
        x = x_train.values.ravel()  
        y = y_train.values.ravel()

        numerator = 0
        denominator = 0

        for i in range(len(x)):
            numerator += (x[i] - x.mean()) * (y[i] - y.mean())
            denominator += (x[i] - x.mean()) ** 2

        self.m = numerator / denominator
        self.b = y.mean() - self.m * x.mean()

    def predict(self, x_test):
        x = x_test.values.ravel()
        return self.m * x + self.b
```
📈 Example Output

Prints slope and intercept

Predicts values correctly

Matches sklearn’s result (for linear datasets)

🛠 Requirements

Python 3.x

NumPy

Pandas

Matplotlib (if visualization is used)

🤝 Contributing

Pull requests are welcome!
If you find issues or want to improve the explanation, feel free to open an issue.

⭐ Support

If this repo helped you understand Linear Regression better, consider giving it a star ⭐ on GitHub!

📬 Contact

Created by Isha Negi — feel free to connect if you want help with ML or Python projects.

