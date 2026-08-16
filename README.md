# Interactive-Sales-Dashboard


# Interactive Sales Dashboard

A portfolio-ready visualization project using **Pandas, Seaborn, Matplotlib, Plotly and Dash**.

## Objective
Analyze sales trends, customer segmentation, product performance and numerical relationships through professional and interactive charts.

## Dataset
The supplied CSV contains **100 records** and 7 fields: `Date`, `Product`, `Quantity`, `Price`, `Customer_ID`, `Region`, `Total_Sales`.

## Visualizations
1. Box plot — price distribution by product
2. Violin plot — sales distribution by region
3. Correlation heatmap — numerical relationships
4. 2×2 multi-plot dashboard
5. Plotly interactive sales trend with hover information
6. Dash dashboard with Region and Product dropdown filters

## Key KPIs
- Total Sales: ₹12,365,048
- Orders: 100
- Average Sale: ₹123,650
- Best Product: Laptop

## Run the Dashboard
```bash
python -m venv venv
# Windows
venv\\Scripts\\activate
# macOS/Linux
source venv/bin/activate
pip install -r requirements.txt
python dashboard.py
```

Open the local Dash URL displayed in the terminal.

## GitHub Structure
```text
interactive-sales-dashboard/
├── dashboard.ipynb
├── dashboard.py
├── sales_data (5).csv
├── requirements.txt
├── README.md
├── dashboard_demo.gif
├── Interactive_Sales_Dashboard_Documentation.pdf
└── visualizations/
    ├── 01_boxplot_price_by_product.png
    ├── 02_violin_sales_by_region.png
    ├── 03_correlation_heatmap.png
    ├── 04_2x2_dashboard.png
    └── 05_interactive_sales_trend.html
```

## Interview Explanation
I used Seaborn for statistical visualization, including distribution plots and correlation analysis. I then used Plotly and Dash to create an interactive dashboard with hover information, KPI cards and product/region filters. The goal was to convert raw transaction data into decision-friendly business insights.

DASHBOARD:
import pandas as pd
import plotly.graph_objects as go
from plotly.subplots import make_subplots
from dash import Dash, dcc, html, Input, Output

df = pd.read_csv("sales_data (5).csv")
df["Date"] = pd.to_datetime(df["Date"])

app = Dash(__name__)
app.title = "Interactive Sales Dashboard"

def card(title, value):
    return html.Div([html.H4(title), html.H2(value)],
        style={"background":"white","padding":"16px","borderRadius":"12px",
               "boxShadow":"0 2px 10px rgba(0,0,0,.08)","textAlign":"center"})

app.layout = html.Div([
    html.H1("Interactive Sales Dashboard", style={"textAlign":"center"}),
    html.P("Sales trends, customer segmentation and product performance",
           style={"textAlign":"center","color":"#666"}),
    html.Div(id="kpis", style={"display":"grid","gridTemplateColumns":"repeat(4,1fr)","gap":"14px"}),
    html.Div([
        html.Label("Region"),
        dcc.Dropdown(id="region",
            options=[{"label":"All Regions","value":"All"}]+
                    [{"label":x,"value":x} for x in sorted(df.Region.unique())],
            value="All", clearable=False),
        html.Br(),
        html.Label("Product"),
        dcc.Dropdown(id="product",
            options=[{"label":"All Products","value":"All"}]+
                    [{"label":x,"value":x} for x in sorted(df.Product.unique())],
            value="All", clearable=False)
    ], style={"background":"white","padding":"18px","borderRadius":"12px","marginTop":"18px"}),
    dcc.Graph(id="charts")
], style={"maxWidth":"1400px","margin":"auto","padding":"24px","fontFamily":"Arial"})

@app.callback(Output("kpis","children"), Output("charts","figure"),
              Input("region","value"), Input("product","value"))
def update(region, product):
    d=df.copy()
    if region!="All": d=d[d.Region==region]
    if product!="All": d=d[d.Product==product]
    total=d.Total_Sales.sum(); orders=len(d); avg=d.Total_Sales.mean() if orders else 0
    best=d.groupby("Product").Total_Sales.sum().idxmax() if orders else "N/A"
    daily=d.groupby("Date",as_index=False).Total_Sales.sum()
    prod=d.groupby("Product",as_index=False).Total_Sales.sum().sort_values("Total_Sales")
    reg=d.groupby("Region",as_index=False).Total_Sales.sum()
    fig=make_subplots(rows=2,cols=2,subplot_titles=("Sales Trend","Product Performance","Regional Sales","Quantity vs Sales"))
    fig.add_trace(go.Scatter(x=daily.Date,y=daily.Total_Sales,mode="lines+markers",name="Sales"),row=1,col=1)
    fig.add_trace(go.Bar(x=prod.Total_Sales,y=prod.Product,orientation="h",name="Product"),row=1,col=2)
    fig.add_trace(go.Bar(x=reg.Region,y=reg.Total_Sales,name="Region"),row=2,col=1)
    fig.add_trace(go.Scatter(x=d.Quantity,y=d.Total_Sales,mode="markers",text=d.Product,
        hovertemplate="Product: %{text}<br>Quantity: %{x}<br>Sales: %{y:,.0f}<extra></extra>",name="Orders"),row=2,col=2)
    fig.update_layout(height=780,template="plotly_white",showlegend=False,hovermode="x unified")
    k=html.Div([card("Total Sales",f"â¹{total:,.0f}"),card("Orders",f"{orders:,}"),
                card("Average Sale",f"â¹{avg:,.0f}"),card("Best Product",best)],
               style={"display":"contents"})
    return k,fig

if __name__ == "__main__":
    app.run(debug=True)



Requirements
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
plotly>=5.18
dash>=2.14
jupyter>=1.0
nbformat>=5.9
pillow>=10.0

