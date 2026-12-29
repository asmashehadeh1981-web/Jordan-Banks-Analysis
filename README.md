# AI-Based Business Intelligence Framework for Jordanian Bank Stock Analysis and Risk Prediction

Graduation project, Business Intelligence and Data Analytics, University of Petra.

The project compares five Jordanian banks on the Amman Stock Exchange (July 2001 to December 2026) and forecasts the volatility of each stock for the next 20 trading days.

![Dashboard](Dashboard_Images/Dashboard_1_Market_Overview.png)

## Results on the test period (2021 to 2026)
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline (last 20 days) | 0.488 | 0.669 | -0.585 |
| **Linear Regression** | **0.402** | **0.525** | **0.023** |
| Random Forest | 0.453 | 0.559 | -0.104 |

## Files
| File | Content |
|---|---|
| `Jordan_Banks_Project.ipynb` | Cleaning, statistics and models (Google Colab) |
| `Jordan_Banks_Dashboard.pbix` | Three Power BI dashboards |
| `Graduation_Project_Documentation.docx` | Full documentation |
| `Graduation_Project_Presentation.pptx` | Presentation |
| `Raw_Data` | Original Excel files, one for each bank |
| `PowerBI_Data` | Clean tables used in Power BI |

## How to run
1. Open the notebook in Google Colab and run the cells in order.
2. Upload the five files from `Raw_Data` when asked.
3. To refresh the dashboard, open Transform data, then Edit parameters, and set `DataFolder` to the path of `PowerBI_Data`, ending with `\`.

Data source: [Amman Stock Exchange](https://www.exchange.jo)
