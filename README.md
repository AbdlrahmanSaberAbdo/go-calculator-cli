# Go Calculator CLI

A simple command-line calculator built with Go and Cobra CLI framework.

## Features

- **Add**: Add two numbers
- **Subtract**: Subtract one number from another  
- **Multiply**: Multiply two numbers with optional rounding

## Installation

```bash
git clone <repository-url>
cd go-calculator-cli
go build -o calc
```

## Usage

### Add Numbers
```bash
./calc add 10 5
# Output: Addition of 10 and 5 = 15.000000.
```

### Subtract Numbers
```bash
./calc subtract 10 3
# Output: Subtraction of 3 from 10 = 7.000000.
```

### Multiply Numbers
```bash
./calc multiply 2.5 4
# Output: Multiplication of 2.5 and 4 = 10.000000.

./calc multiply 2.5 4 --round
# Output: Multiplication of 2.5 and 4 = 10.00.
```

## Available Commands

- `add` (alias: `addition`) - Add 2 numbers
- `subtract` (alias: `sub`) - Subtract a number from another
- `multiply` (alias: `mul`, `multiple`, `multi`) - Multiply 2 numbers

## Flags

- `--round, -r` - Round multiplication results to 2 decimal places

## Project Structure

```
cmd/
├── add.go      # Add command definition
├── subtract.go # Subtract command definition  
├── multiply.go # Multiply command definition
├── zero.go     # Business logic functions
└── root.go     # Root command definition
```

## Requirements

- Go 1.19+
- Cobra CLI framework

## License

MIT
