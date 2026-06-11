# Warranty & DTC Unified Dealer Tool

A single-file HTML diagnostic tool for warranty and DTC (Diagnostic Trouble Code) lookup.

## Data Sources

| Panel | File | Sheet |
|-------|------|-------|
| DTC Search / Category Lookup | `Warranty_Issue_Instruction_to_Dealer_V8_20260608.xlsx` | `v8 Eng to Warranty` |
| DTC Manual | `DTC_Manual_For_Warranty_V2_20260608.xlsx` | `V2_20260608` |

## Usage

Open `index.html` directly in any browser — no server required.

### Supported input formats
- `B100300` / `B1003-00` / `B1003 00`
- `U147400` / `U1474-00` / `U1474 00`

## Panels

- **DTC Search** — Search by DTC code, shows cols A/B/D/E/G/H from Warranty V8
- **Category Lookup** — Browse by Main → Sub category dropdown
- **DTC Manual** — Search by DTC code, shows cols E/F/G/K/L/M from DTC Manual V2

## Version
- Warranty: V8_20260608
- DTC Manual: V2_20260608
