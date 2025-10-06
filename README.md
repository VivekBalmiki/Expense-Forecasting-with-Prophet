# Monthly Expense Forecasting using Prophet

This project focuses on time-series forecasting to predict a company's total monthly expenses for the next 12 months using Prophet, a powerful forecasting library developed by Facebook.

## 🎯 Project Goal

The primary objective is to analyze historical expense data to identify trends and seasonality, and then build a reliable forecasting model. The resulting forecast can help in strategic financial planning, resource allocation, and budgeting.

## 📂 Project Workflow

1.  **Data Loading and Cleaning:** The initial transactional expense dataset was loaded and cleaned to handle duplicates and ensure data quality.
2.  **Time Series Resampling:** The raw transactional data was aggregated into monthly totals by resampling the time series. This step was crucial to prepare the data for monthly forecasting.
3.  **Data Preparation for Prophet:** The aggregated data was formatted into the `ds` (datestamp) and `y` (target value) structure required by the Prophet library.
4.  **Model Training & Forecasting:** A Prophet model was trained on the historical monthly data, and then used to generate a forecast for the upcoming 12 months.
5.  **Visualization & Analysis:** The forecast and its underlying components (trend and seasonality) were visualized to extract actionable insights.

## 📈 Results & Key Insights

### Forecast for the Next 12 Months
The model's forecast for the next year is visualized below, showing the predicted monthly expenses (`yhat`) along with the uncertainty interval.

![Prophet Forecast Plot](images/prophetForecastPlot.png)

### Trend and Seasonality Analysis
By breaking down the forecast into its components, we can uncover the core drivers of the expense patterns.

![Prophet Components Plot](images/prophetComponentsPlot.png)

* **Overall Trend:** The trend component shows a clear and steady **upward trajectory**, indicating that company expenses are consistently growing over time.
* **Yearly Seasonality:** The model identified a strong **yearly seasonal pattern**. Expenses tend to peak around **May and June** and show a significant dip in the latter half of the year. This recurring pattern is critical for seasonal budget planning.

## 🛠️ Tech Stack

* **Python**
* **Libraries:** Pandas, Prophet (fbprophet), Matplotlib, Plotly

## 🚀 How to Run

1.  Clone the repository.
2.  Navigate to the project directory.
3.  Install the required dependencies: `pip install -r requirements.txt`
4.  Open and run the Jupyter Notebook in the `/notebooks` folder.