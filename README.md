# Periodic Table Database

A relational PostgreSQL database project that stores chemical element information and provides a Bash command-line application to search for elements.

## Project Overview

The database organizes periodic table information into three related tables:

- **elements:** Atomic number, chemical symbol, and element name.
- **properties:** Atomic mass, melting point, boiling point, and type ID.
- **types:** Element classifications, including metals, nonmetals, and metalloids.

The tables are connected through primary and foreign keys to maintain data consistency.

## Technologies

- PostgreSQL
- SQL
- Bash
- psql CLI

## Project Files

| File | Description |
|---|---|
| `periodic_table.sql` | Database schema, constraints, and element records. |
| `element.sh` | Bash application for searching chemical elements. |

## Key Features

- Search elements by atomic number.
- Search elements by chemical symbol.
- Search elements by element name.
- Retrieve information from multiple tables using INNER JOIN.
- Use USING to simplify join conditions.
- Handle missing arguments and invalid searches.
- Display detailed element properties in the terminal.

## Example Usage

```bash
./element.sh 1
```

Search using a chemical symbol:

```bash
./element.sh H
```

Search using an element name:

```bash
./element.sh Hydrogen
```

Example output:

```text
The element with atomic number 1 is Hydrogen (H).
It's a nonmetal, with a mass of 1.008 amu.
Hydrogen has a melting point of -259.1 celsius
and a boiling point of -252.9 celsius.
```

## Setup

Requirements: PostgreSQL and the `psql` command-line tool.

Clone the repository:

```bash
git clone https://github.com/starboy679/periodic-table-database.git
cd periodic-table-database
```

Restore the database:

```bash
psql -U postgres -f periodic_table.sql
```

Make the script executable:

```bash
chmod +x element.sh
```

Run a lookup:

```bash
./element.sh 8
```

Note: The script uses the PostgreSQL role `freecodecamp` by default. Update its connection settings if your local PostgreSQL configuration is different.

## Skills Demonstrated

- Relational database design
- Primary and foreign keys
- Database normalization concepts
- SQL INNER JOIN and USING
- Bash scripting and conditional logic
- Command-line argument handling
- Connecting Bash applications to PostgreSQL

## Author

**Abdalbagi Mokhtar**

GitHub: [@starboy679](https://github.com/starboy679)

Part of the [freeCodeCamp Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).
