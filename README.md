# IndiCaaS Logic Engine

## Overview

The Logic Engine is a Python-based microservice responsible for:
- **RBI Validation**: Validates invoice data against RBI Master Circular rules
- **Excel Parsing**: Parses Excel/CSV uploads from SAP/Tally formats
- **STPI XML Generation**: Generates STPI-compliant XML for SOFTEX filings
- **Data Sanitization**: Normalizes and cleans invoice data
- **Compliance Rules**: Implements business logic for various compliance types

## Tech Stack

- **Python**: 3.12+
- **Framework**: FastAPI
- **Libraries**: pandas, pydantic, lxml, openpyxl
- **Testing**: pytest
- **Code Quality**: black, isort, mypy, ruff

## Status

🚧 **In Development** - Phase 1 (SOFTEX Wedge)

## Related Repositories

- [indicaas-core-api](https://github.com/IndiCaaS/indicaas-core-api) - API Gateway & Orchestration
- [indicaas-infrastructure](https://github.com/IndiCaaS/indicaas-infrastructure) - Database & Infrastructure
- [indicaas-contracts](https://github.com/IndiCaaS/indicaas-contracts) - Shared Type Definitions

## License

Proprietary - © 2025 IndiCaaS
