# Inventory-Report
Flow-through inventory report
icr-home-reporting/
│
├── README.md
├── requirements.txt
├── .gitignore
├── config/
│   ├── settings.py
│   └── customers.py
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── archive/
│
├── reports/
│   ├── excel/
│   ├── pdf/
│   ├── powerpoint/
│   └── executive_summary/
│
├── src/
│   ├── import_data.py
│   ├── clean_data.py
│   ├── inventory_aging.py
│   ├── cash_flow.py
│   ├── gross_margin.py
│   ├── inventory_turns.py
│   ├── shipping_dashboard.py
│   ├── production_dashboard.py
│   ├── customer_profitability.py
│   ├── executive_summary.py
│   └── run_all_reports.py
│
├── templates/
│   ├── dashboard.xlsx
│   ├── executive_summary.docx
│   └── management_report.pptx
│
└── tests/
