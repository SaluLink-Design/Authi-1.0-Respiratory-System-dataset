# Authi 1.0 - Respiratory System Treatment Mapping Assistant

## Overview

Authi 1.0 is an AI model designed to map respiratory system conditions to their corresponding diagnostic and ongoing management treatment baskets based on Prescribed Minimum Benefits (PMB). The system ensures that when a condition is queried, it retrieves and presents structured treatment information aligned with medical standards.

## Features

- **Condition Mapping**: Maps respiratory conditions to their treatment baskets
- **Diagnostic Basket**: Contains procedures and tests for confirming diagnosis
- **Ongoing Management Basket**: Contains procedures for long-term monitoring
- **ICD-10 Integration**: Links conditions to their ICD-10 codes and descriptions
- **Interactive CLI**: User-friendly command-line interface
- **Data Export**: Export functionality to JSON format
- **Comprehensive Coverage**: Detailed procedure codes and coverage limits

## Supported Conditions

- **Asthma** (J45.0, J45.1, J45.8, J45.9, J46)
- **Bronchiectasis** (J47, Q33.4)
- **Chronic Obstructive Pulmonary Disease (COPD)** (J43.0, J43.1, J43.2, J43.8, J43.9, J44.0, J44.1, J44.8, J44.9)

## Installation

1. Ensure you have Python 3.7+ installed
2. Clone or download the project files
3. Place the CSV data files in the same directory:
   - `Respiratory System Condtions.csv`
   - `Respiratory System Treatment.csv .csv`

## Usage

### Interactive Command Line Interface

Run the interactive CLI:

```bash
python authi_cli.py
```

#### Available Commands

- `help` or `h` - Show help information
- `list` or `ls` - List all available conditions
- `query <condition>` - Get detailed treatment information
- `summary <condition>` - Get formatted summary
- `stats` - Show dataset statistics
- `export <file>` - Export data to JSON
- `reload` - Reload data from CSV files
- `quit` or `exit` or `q` - Exit the application

#### Example Usage

```
🔍 Authi 1.0> list
📋 Available Conditions (3):
  • Asthma
  • Bronchiectasis
  • Chronic Obstructive Pulmonary Disease

🔍 Authi 1.0> query Asthma
🔍 Detailed Information for: Asthma
============================================================

📋 ICD-10 Codes:
   • J45.0: Predominantly allergic asthma
   • J45.1: Nonallergic asthma
   • J45.8: Mixed asthma
   • J45.9: Asthma, unspecified
   • J46: Status asthmaticus

🔬 DIAGNOSTIC BASKET:
   1. Flow volume test
      Code: 1188 or 1186
      Coverage: 1 procedure(s)

   2. Peak flow
      Code: 1192
      Coverage: 1 procedure(s)

🏥 ONGOING MANAGEMENT BASKET:
   1. Flow volume test
      Code: 1188 or 1186
      Coverage: 2 procedure(s)
      Specialist Coverage: 2 per year

   2. Peak flow
      Code: 1192
      Coverage: 3 procedure(s)
```

### Programmatic Usage

```python
from authi_model import AuthiModel

# Initialize the model
authi = AuthiModel()

# Load data
authi.load_data("Respiratory System Condtions.csv", "Respiratory System Treatment.csv .csv")

# Query a condition
result = authi.query_condition("Asthma")
if result:
    print(f"Found {len(result['diagnostic_basket']['procedures'])} diagnostic procedures")
    print(f"Found {len(result['ongoing_management_basket']['procedures'])} ongoing management procedures")

# Get formatted summary
summary = authi.get_condition_summary("COPD")
print(summary)

# Export data
authi.export_data("exported_data.json")
```

## Data Structure

### Input Files

1. **Respiratory System Condtions.csv**
   - Contains chronic conditions with ICD-10 codes and descriptions
   - Columns: CHRONIC CONDITIONS, ICD10 Code, ICD10 Description

2. **Respiratory System Treatment.csv .csv**
   - Contains treatment baskets for each condition
   - Columns: CONDITION, DIAGNOSTIC BASKET (description, code, coverage), ONGOING MANAGEMENT BASKET (description, code, coverage, specialist coverage)

### Output Structure

Each condition contains:

- **Name**: Condition name
- **ICD Codes**: List of ICD-10 codes
- **Descriptions**: List of ICD-10 descriptions
- **Diagnostic Basket**: Procedures for initial diagnosis
- **Ongoing Management Basket**: Procedures for long-term care

Each procedure contains:

- **Description**: Procedure/test description
- **Code**: Medical procedure code
- **Coverage Count**: Number of procedures covered
- **Specialist Coverage**: Annual specialist coverage (if applicable)

## Architecture

### Core Components

1. **AuthiModel**: Main model class handling data loading and mapping
2. **Condition**: Data class representing a respiratory condition
3. **TreatmentBasket**: Data class representing diagnostic or ongoing management procedures
4. **Procedure**: Data class representing individual medical procedures
5. **AuthiCLI**: Interactive command-line interface

### Data Flow

1. **Load Conditions**: Parse CSV file with condition data
2. **Load Treatments**: Parse CSV file with treatment data
3. **Map Data**: Link conditions to their corresponding treatment baskets
4. **Query Interface**: Provide methods to retrieve condition information
5. **Export**: Save processed data to JSON format

## Error Handling

The system includes comprehensive error handling for:

- Missing CSV files
- Malformed data
- Invalid condition queries
- File I/O errors
- Data parsing errors

## Testing

Test the implementation with sample queries:

```bash
python authi_model.py
```

This will run the main function with example queries and export functionality.

## File Structure

```
Authi 1.0 Respiraypry training/
├── authi_model.py              # Core model implementation
├── authi_cli.py               # Interactive CLI interface
├── requirements.txt           # Dependencies (none required)
├── README.md                  # This documentation
├── Respiratory System Condtions.csv    # Input data
├── Respiratory System Treatment.csv .csv  # Input data
└── authi_export.json         # Generated export file
```

## Future Enhancements

- Web interface
- Database integration
- Additional condition types
- Real-time data updates
- API endpoints
- Machine learning integration for condition matching

## License

This project is designed for medical training and educational purposes. Please ensure compliance with relevant medical data regulations when using in production environments.

## Support

For questions or issues, please refer to the code documentation or contact the development team.
