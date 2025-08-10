# Installation Guide

## Prerequisites
- Python 3.9+ 
- Azure account (free tier)
- Git installed
- VS Code (recommended)

## 1. Clone Repository
```bash
git clone https://github.com/C-dan93/oil-price-analysis-uk.git
cd oil-price-analysis-uk
```
## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Required libraries will be automatically installed:
* azure-storage-blob
* pandas
* requests
* python-dotenv
* matplotlib

## 3. Environment Setup

* Contact project team for Azure credentials
* Copy .env.example to .env
* Add your connection string:

```
AZURE_CONNECTION_STRING=your_connection_string_here
```

## 4. Test Your Setup

```bash
python src/azure_connection.py
```

You should see: ✅ Connection successful!

## 5. Run the Analysis

```bash
python src/data_integration_with_real_co2.py
```