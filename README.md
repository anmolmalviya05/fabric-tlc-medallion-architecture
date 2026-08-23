# Fabric Medallion Architecture: NYC TLC Taxi Trip Data

A complete medallion architecture implementation in Microsoft Fabric for analyzing NYC Taxi and Limousine Commission (TLC) trip data for all 2025 vehicle types.

## 📊 Project Overview

This project follows the medallion architecture pattern with three layers:

```
Bronze Layer (Raw)
    ↓
Silver Layer (Cleaned)
    ↓
Gold Layer (Aggregated & Analytics-Ready)
```

### Data Coverage
- **Vehicle Types**: Yellow Taxi, Green Taxi, For-Hire Vehicle (FHV), High Volume For-Hire Vehicle (HVFHV)
- **Time Period**: All available 2025 months
- **Source**: [NYC TLC Official Site](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- **Format**: Parquet files

## 📁 Project Structure

```
fabric-tlc-medallion-architecture/
├── README.md                                 # This file
├── SETUP_GUIDE.md                           # Step-by-step setup instructions
├── notebooks/
│   ├── 01_bronze_ingestion.py               # Download & load raw data
│   ├── 02_silver_transformation.py          # Data cleaning & standardization
│   └── 03_gold_dimensional_modeling.py      # Dimensional tables & fact tables
├── sql/
│   ├── 01_bronze_schema.sql                 # Bronze layer table definitions
│   ├── 02_silver_schema.sql                 # Silver layer table definitions
│   ├── 03_gold_schema.sql                   # Gold layer dimensional model
│   └── 04_analytics_views.sql               # Reporting views for Power BI
├── config/
│   ├── tlc_data_catalog.json                # Data source mappings
│   └── medallion_config.json                # Architecture configuration
├── powerbi/
│   ├── semantic_model.json                  # Power BI semantic model definition
│   └── measures_dax.txt                     # DAX measure definitions
└── documentation/
    ├── data_dictionary.md                   # Column definitions
    └── architecture_notes.md                # Design decisions
```

## 🚀 Quick Start

### Prerequisites
- Microsoft Fabric workspace access
- Python 3.8+
- PySpark notebook environment in Fabric
- SQL Analytics endpoint

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/anmolmalviya05/fabric-tlc-medallion-architecture
   cd fabric-tlc-medallion-architecture
   ```

2. **Read setup guide**
   ```
   See SETUP_GUIDE.md for detailed configuration
   ```

3. **Run notebooks in sequence**
   - `01_bronze_ingestion.py` - Download TLC data
   - `02_silver_transformation.py` - Clean and standardize
   - `03_gold_dimensional_modeling.py` - Create dimensions and facts

4. **Execute SQL scripts**
   - Run in SQL Analytics endpoint in order

5. **Create Power BI semantic model**
   - Use `semantic_model.json` configuration

## 📊 Data Model

### Dimension Tables (dim_*)
- `dim_pickup_location` - Pickup taxi zones
- `dim_dropoff_location` - Dropoff taxi zones
- `dim_payment_type` - Payment methods
- `dim_vendor` - Taxi vendors (Yellow/Green/FHV/HVFHV)
- `dim_rate_code` - Rate code types
- `dim_date` - Conformed date dimension
- `dim_vehicle_type` - Vehicle type classification

### Fact Tables (fact_*)
- `fact_trip_events` - Core trip facts (yellow, green, FHV, HVFHV unioned)
- `fact_trip_aggregate_daily` - Daily aggregated metrics

### Lookup Tables
- `lookup_taxi_zones` - Zone master data
- `lookup_payment_type_mapping` - Payment type codes
- `lookup_vehicle_type_mapping` - Vehicle type codes

## 🔄 Data Flow

```
TLC Source Files (Parquet)
    ↓
BRONZE: raw_trip_data_* tables
    ↓
SILVER: trip_data_cleaned, lookup tables normalized
    ↓
GOLD: dim_* and fact_* tables
    ↓
Analytics Views (vw_trip_analytics_*)
    ↓
Power BI Semantic Model
```

## 📈 Key Metrics

The semantic model includes:
- **Total Trip Count**
- **Total Revenue (Fare + Tip + Tolls)**
- **Average Trip Distance**
- **Average Fare per Trip**
- **Tip Percentage**
- **Trip Duration (seconds)**
- **Passenger Count Distribution**
- **Payment Type Distribution**

## 📝 Naming Conventions

- **Bronze tables**: `raw_*`
- **Silver tables**: `*_cleaned`
- **Gold dimensions**: `dim_*`
- **Gold facts**: `fact_*`
- **Lookups**: `lookup_*`
- **Analytics views**: `vw_*`

## 🔐 Security & Best Practices

- Data is staged in Lakehouse (not directly in Power BI)
- PII handling follows TLC data governance
- Row-level security can be implemented via Power BI
- Fact tables are immutable (append-only)
- Dimensions support SCD Type 1 updates

## 📞 Support

For issues or questions:
1. Check `SETUP_GUIDE.md` for troubleshooting
2. Review `data_dictionary.md` for column references
3. See `architecture_notes.md` for design rationale

## 📄 License

MIT License - See LICENSE file for details

---

**Last Updated**: August 2025
**Status**: Ready for Fabric deployment
