# 📊 Regression Model - Profit Prediction App

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30.0-FF4B4B.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.2-F7931E.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**A Machine Learning web application for predicting business profit based on R&D, Administration, and Marketing expenditures**

[Demo](https://share.streamlit.io/user/ketsar28) · [Report Bug](https://github.com/ketsar28/regression-app/issues) · [Request Feature](https://github.com/ketsar28/regression-app/issues)

</div>

---

## 📋 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Model Information](#model-information)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Connect With Me](#connect-with-me)
- [Copyright](#copyright)

---

## 🎯 About The Project

This project is a **Regression Model Application** built with Streamlit that predicts business profit based on three key financial indicators:
- **R&D Spending** (Research & Development)
- **Administration Costs**
- **Marketing Budget**
- **Business Location** (New York, California, or Florida)

The application uses a pre-trained machine learning model to provide real-time profit predictions, helping businesses make data-driven decisions about resource allocation and investment strategies.

---

## ✨ Features

- 🎨 **Interactive UI**: Clean and intuitive user interface built with Streamlit
- 🔮 **Real-time Predictions**: Instant profit predictions based on input parameters
- 📊 **Multi-factor Analysis**: Considers R&D, Administration, Marketing, and Location
- 🚀 **Fast Performance**: Optimized model for quick predictions
- 📱 **Responsive Design**: Works seamlessly on different screen sizes
- 💾 **Pre-trained Model**: Uses a saved regression model (`model_regresi_terbaik.pkl`)

---

## 🛠️ Technologies Used

This project leverages the following technologies and libraries:

- **Python 3.8+** - Core programming language
- **Streamlit 1.30.0** - Web application framework
- **scikit-learn 1.3.2** - Machine learning library
- **pandas 2.1.4** - Data manipulation and analysis
- **NumPy 1.26.2** - Numerical computing
- **XGBoost 1.7.6** - Gradient boosting framework
- **LightGBM 4.1.0** - Gradient boosting framework
- **Pickle** - Model serialization

---

## 📥 Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/ketsar28/regression-app.git
   cd regression-app
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Open your browser**
   - The application will automatically open at `http://localhost:8501`
   - If not, navigate to the URL shown in your terminal

---

## 🚀 Usage

1. **Launch the application** using the command `streamlit run app.py`

2. **Input your business parameters:**
   - **R&D**: Enter your Research & Development spending
   - **Administrasi**: Enter your Administration costs
   - **Marketing**: Enter your Marketing budget
   - **Lokasi**: Select your business location (New York, California, or Florida)

3. **View Prediction:**
   - The predicted profit will be displayed at the bottom of the page
   - Adjust the parameters to see how different investments affect profit

### Example Input:
- R&D: 150,000.2
- Administrasi: 140,000.3
- Marketing: 300,000.1
- Lokasi: New York

---

## 🤖 Model Information

The regression model (`model_regresi_terbaik.pkl`) has been trained on historical business data to predict profit outcomes. The model considers:

- **Input Features:**
  - R&D Spending (continuous)
  - Administration Costs (continuous)
  - Marketing Budget (continuous)
  - Business Location (categorical: New York, California, Florida)

- **Output:**
  - Predicted Profit (continuous value, rounded to 2 decimal places)

- **Model Type:** Regression Model (saved as pickle file)

---

## 📁 Project Structure

```
regression-app/
│
├── app.py                          # Main Streamlit application
├── model_regresi_terbaik.pkl       # Pre-trained regression model
├── requirements.txt                 # Python dependencies
├── Procfile                         # Deployment configuration
├── setup.sh                         # Setup script
└── README.md                        # Project documentation
```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📱 Connect With Me

I'd love to connect with you! Feel free to reach out through any of these platforms:

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat_Now-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hi%20Ketsar!)

</div>

---

## 📄 Copyright

**Copyright © 2024 Ketsar Ali. All Rights Reserved.**

This project is created and maintained by **Ketsar Ali**.

<div align="center">

Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)

⭐ If you find this project useful, please consider giving it a star!

</div>
