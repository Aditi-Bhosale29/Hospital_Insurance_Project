# 🏥 Medical Insurance Price Prediction System

## 📌 Project Overview

The **Medical Insurance Price Prediction System** is a Machine Learning-based web application developed using Python and Streamlit.

The main purpose of this project is to estimate medical insurance charges based on different customer and health-related factors.

Users can provide information such as age, gender, BMI, number of children, smoking status, and residential region. The application uses a trained Machine Learning model to generate an estimated insurance charge.

This project demonstrates how Machine Learning can be used to analyze data and predict medical insurance costs.

## ✨ Features

- **User-Friendly Interface:** Simple and interactive Streamlit application.
- **Customer Details:** Collects customer information through the sidebar.
- **Insurance Prediction:** Uses a trained Machine Learning model to estimate insurance charges.
- **Estimated Cost:** Displays the predicted insurance amount in Indian Rupees (₹).
- **Interactive Inputs:** Provides selection boxes and number inputs for customer details.
- **Visual Design:** Attractive interface with a gradient background.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Streamlit** – Web application development
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Scikit-learn** – Machine Learning
- **Pickle** – Saving and loading the trained model

## 📂 Project Structure

```text
Hospital_Insurance_Project/
│
├── app.py              # Main Streamlit application
├── insurance.csv       # Insurance dataset
├── model.pkl           # Trained Machine Learning model
├── requirements.txt    # Required Python libraries
└── README.md           # Project documentation
```

## 📊 Input Parameters

The project uses the following parameters:

| Parameter | Description |
|---|---|
| Age | Customer's age |
| Gender | Male or Female |
| BMI | Body Mass Index |
| Children | Number of children |
| Smoker | Smoking status |
| Region | Residential region |

## ⚙️ Installation and Setup

Follow these steps to run the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Aditi-Bhosale29/Hospital_Insurance_Project.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Hospital_Insurance_Project
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Streamlit Application

```bash
streamlit run app.py
```

### Step 5: Open in Browser

After executing the command, Streamlit will provide a local URL.

Open that URL in your browser to access the Medical Insurance Price Prediction System.

## 🔍 How It Works

1. Open the Medical Insurance Price Prediction application.
2. Enter customer details such as age, gender, BMI, and other parameters.
3. Click on the **Predict Charges** button.
4. The Machine Learning model generates an estimated insurance charge.
5. View the prediction result displayed on the application.

## 🎯 Project Objective

The objective of this project is to develop a simple Machine Learning-based application that estimates medical insurance costs using customer information and health-related factors.

It helps demonstrate the practical application of Machine Learning in the healthcare insurance domain.

## 🚀 Future Improvements

- Improve prediction accuracy using advanced Machine Learning algorithms.
- Add more customer health-related parameters.
- Display additional data visualizations.
- Add prediction history.
- Deploy the application online.

## ⚠️ Disclaimer

This application is developed for educational and informational purposes only. The predicted insurance charges are estimates and may differ from actual insurance costs. The results should not be considered official insurance quotations.

## 👩‍💻 Author

**Aditi Bhosale**

GitHub: [Aditi-Bhosale29](https://github.com/Aditi-Bhosale29)

---

⭐ If you find this project useful, consider giving the repository a star!
