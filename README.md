# Smart-Expense-Analyzer-Budget-Predictor

import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
import numpy as np
import os
from datetime import datetime

FILE = "data.csv"

# Ensure file exists
if not os.path.exists(FILE):
    df = pd.DataFrame(columns=["date", "category", "amount"])
    df.to_csv(FILE, index=False)
Add Expense
def add_expense():
    amount = float(input("Enter amount: "))
    category = input("Enter category (Food/Travel/Bills/etc): ")
    date = datetime.now().strftime("%Y-%m-%d")

    new_data = pd.DataFrame([[date, category, amount]],
                            columns=["date", "category", "amount"])

    new_data.to_csv(FILE, mode='a', header=False, index=False)
    print("✅ Expense added!")

    View Summary
def view_summary():
    df = pd.read_csv(FILE)

    if df.empty:
        print("No data available.")
        return

    print("\n💰 Total Spending: ₹", df["amount"].sum())

    print("\n📊 Category-wise Spending:")
    print(df.groupby("category")["amount"].sum())

    Show Charts
def show_chart():
    df = pd.read_csv(FILE)

    if df.empty:
        print("No data to display.")
        return

    df.groupby("category")["amount"].sum().plot(kind="pie", autopct="%1.1f%%")
    plt.title("Spending Distribution")
    plt.ylabel("")
    plt.show()
Predict Future Expense
def predict_expense():
    df = pd.read_csv(FILE)

    if len(df) < 5:
        print("Not enough data for prediction (add more expenses).")
        return

    df["date"] = pd.to_datetime(df["date"])
    df["day"] = df["date"].dt.day

    X = df[["day"]]
    y = df["amount"]

    model = LinearRegression()
    model.fit(X, y)

    future_day = np.array([[31]])
    prediction = model.predict(future_day)

    print(f" Predicted expense for day 31: ₹{prediction[0]:.2f}")
Budget Check
def check_budget():
    limit = float(input("Enter your budget limit: "))
    df = pd.read_csv(FILE)

    total = df["amount"].sum()

    print(f"Total expenses: ₹{total}")

    if total > limit:
        print("⚠️ Budget exceeded!")
    else:
        print("✅ Within budget")
        Main Menu
def main():
    while True:
        print("\n====== Finance Tracker ======")
        print("1. Add Expense")
        print("2. View Summary")
        print("3. Show Chart")
        print("4. Predict Expense")
        print("5. Check Budget")
        print("6. Exit")

        choice = input("Choose option: ")

        if choice == "1":
            add_expense()
        elif choice == "2":
            view_summary()
        elif choice == "3":
            show_chart()
        elif choice == "4":
            predict_expense()
        elif choice == "5":
            check_budget()
        elif choice == "6":
         print("Goodbye!")
            break
        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
    
