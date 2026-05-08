Influenza Time Series Prediction: A Hybrid Framework Integrating SARIMA and LSTM/GRU
📌 Introduction
Influenza and other respiratory infectious diseases exhibit complex temporal dynamics influenced by multiple factors, including long-term trends, annual seasonality, short-term stochastic fluctuations, and nonlinear transmission mechanisms. Traditional statistical models, such as Seasonal Autoregressive Integrated Moving Average (SARIMA), are effective in capturing linear trend and periodic structures due to their strong interpretability and stability. However, they often fail to account for sudden outbreaks, multi-peaked patterns, and asymmetric decays, which are central to understanding the nonlinear dynamics of infectious disease spread.

On the other hand, while deep learning models like Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU) excel in learning nonlinear patterns, they may suffer from overfitting and lack sufficient interpretability when faced with limited data. Therefore, integrating the structural interpretability of statistical models with the nonlinear learning capability of deep learning models has become a key research direction to enhance the accuracy, stability, and practical utility of influenza prediction and early warning systems.

In this study, we propose a hybrid time series forecasting framework that combines SARIMA for extracting interpretable seasonal patterns and LSTM/GRU for modeling residual nonlinear dynamics. This approach aims to provide a unified and robust model for forecasting influenza outbreaks across multiple countries and subtypes, while maintaining interpretability and adaptability to real-world contingencies.

🧠 Research Objectives
This research focuses on three core scientific questions in the context of influenza time series modeling:

Can influenza time series be stably decomposed into an interpretable linear seasonal component and a learnable nonlinear residual component?

We aim to validate the structural validity of hybrid statistical-deep learning models for public health time series.

What are the differences in forecasting performance between SARIMA, SARIMA–GRU, and SARIMA–LSTM across different countries and subtypes?

We compare these models to understand regional and subtype-specific nonlinear complexities, and assess the adaptability of different recurrent mechanisms to residual dynamics.

How do static forecasting and rolling forecasting strategies affect the model’s ability to track flu trends and identify outbreak peaks?

We evaluate the impact of error accumulation, state updating, and the integration of new observations on long-term predictability and peak detection in real-time.

📈 Methodology
1. Linear Seasonal Structure Extraction with SARIMA
We employ SARIMA to model the linear seasonal trends and long-term dynamics of time series data.

Data Preprocessing: Log transformation, seasonal differencing, and autocorrelation modeling are applied to capture the underlying linear structure.
2. Nonlinear Residual Modeling with LSTM and GRU
After decomposing the data into linear and nonlinear components, we use LSTM and GRU to capture the nonlinear residual patterns that SARIMA cannot explain.

LSTM: Models long-term dependencies and seasonality through input gate, forget gate, output gate, and cell state mechanisms.
GRU: Offers a simplified structure that uses update gate and reset gate to efficiently capture short-term residual patterns.
3. Season Encoding with Sine–Cosine Functions
To enhance the model's ability to learn periodic behavior over 52 weeks, we incorporate sine and cosine season encoding in the input features, reflecting the annual cycle of respiratory infections.

4. Hybrid Modeling Framework: SARIMA-LSTM and SARIMA-GRU
The SARIMA–LSTM and SARIMA–GRU models are designed with a double-decomposition approach:

First, SARIMA models the linear seasonal trend.
Then, LSTM/GRU models the residual (nonlinear) deviations from the trend.
This allows the model to capture both linear and nonlinear dynamics simultaneously within a single prediction framework.

🌍 Dataset Overview
The study uses weekly influenza surveillance data from nine countries and regions with distinct climatic and demographic conditions:

Australia
Brazil
Canada
China
China Hong Kong SAR
France
Germany
Japan
United States
Specifically, we focus on Influenza A (INF_A) and Influenza B (INF_B) subtypes. To minimize the impact of external disruptions such as the global spread of SARS-CoV-2 (the virus that causes COVID-19), we limit the data to the period before 2020, ensuring a more consistent baseline for before the pandemic's influence.

🔄 Forecasting Strategies
We evaluate two forecasting strategies to align with real-world public health monitoring scenarios:

1. Static Forecasting
In this approach, the model uses all training data to generate forecasts for the entire validation time horizon at once.
It is useful for long-term trend analysis and annual pattern validation.
2. Rolling Forecasting
In this approach, the model is updated incrementally with each new observation.
A buffer of observed residuals is maintained and refined seamlessly without retraining the neural network.
It reflects the dynamic and real-time behavior of the flu surveillance system, enhancing the model’s ability to capture real-world temporal dynamics and detect peaks.
📊 Evaluation and Results
We systematically compare the performance of the following models across all countries and subtypes:

SARIMA (linear-only)
SARIMA–GRU
SARIMA–LSTM
The evaluation includes:

Prediction accuracy (e.g., MAE, RMSE)
Peak detection reliability
Model stability across different regions and subtypes
Computational efficiency of static vs. rolling forecasting
Our experiments reveal:

The hybrid models (SARIMA–GRU and SARIMA–LSTM) outperform the linear SARIMA model in terms of capturing nonlinear residual dynamics.
GRU tends to perform better in scenarios with shorter residual patterns, while LSTM excels in modeling long-range dependencies.
The rolling forecasting strategy provides better real-time tracking performance and peak identification accuracy when compared to static forecasting.
🧾 Contributions
A structured hybrid forecasting framework that integrates statistical decomposition and deep learning residual modeling for influenza time series.
A novel sine–cosine season encoding approach to capture the annual cycle of flu transmission.
A data-driven evaluation of SARIMA–GRU and SARIMA–LSTM across nine countries and two flu subtypes, highlighting regional and subtype-specific nonlinear complexities.
An end-to-end implementation and benchmark of static and rolling forecasting strategies, demonstrating their practical value in real-world public health monitoring systems.
📌 Applications and Implications
The proposed hybrid framework offers a robust, interpretable, and flexible approach to flu forecasting, with implications for:

Early warning systems for influenza outbreaks
Dynamic public health resource allocation
Comparison of regional flu spread patterns
Modeling of seasonal variations in other infectious diseases
🧰 Tools and Technologies
Programming Language: Python
Libraries Used:
statsmodels for SARIMA
TensorFlow/Keras for LSTM and GRU
pandas and numpy for data preprocessing
Visualization Tools: matplotlib, seaborn, and plotly
📦 How to Run the Code
To run the code, follow these steps:

Clone the repository:

Bash
git clone [your-repo-url]
cd [your-repo-directory]
Install dependencies:

Bash
pip install -r requirements.txt
Run the main script:

Bash
python main.py
🚀 Future Work
Future directions include:

Expanding to other respiratory diseases (e.g., RSV, measles)
Incorporating external variables such as temperature, humidity, and social mobility into the models
Improving the interpretability of deep learning components
Applying the framework to real-time forecasting systems
📋 Acknowledgments
This study is supported by a grant with [your funding source or institution], and the data used are sourced from [your data source, e.g., WHO, CDC, etc.].

🔐 License
This project is licensed under the MIT License - see the LICENSE.md file for details.

📌 Contact
For questions or collaboration opportunities, please contact:

Author: [WangShaobao]
Email: [2558222101@qq.com]
GitHub: [WangShaobao]
