<div align="center">

# Kopi
### The Developer Database Slicer

[![Build Status](https://github.com/heymickdoc/kopi/actions/workflows/dotnet.yml/badge.svg)](https://github.com/heymickdoc/kopi/actions)
[![NuGet Version](https://img.shields.io/nuget/v/Kopi.svg)](https://www.nuget.org/packages/Kopi/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Stop waiting for 500GB backups. Start coding with realistic, relational data in seconds.**

[**Installation**](#installation) • [**Quick Start**](#quick-start) • [**How It Works**](#how-it-works) • [**Community vs. Pro**](#community-vs-pro) • [**Documentation**](https://kopidev.com/docs)

</div>

---

## What is Kopi?

Kopi is a cross-platform **.NET 8** CLI tool that solves the database bloat problem in local development.

Instead of restoring a massive production backup just to build or test a feature, Kopi creates a **surgical slice** of your database. You specify the target tables you need (e.g., `Users`, `Orders`), and Kopi automatically:

1. **Inspects** your source database schema in strict read-only (`SELECT`-only) mode.
2. **Spins up** an ephemeral local Docker container (SQL Server or PostgreSQL).
3. **Replicates** the target schema structure (tables, constraints, views, stored procedures).
4. **Traverses** the foreign-key dependency graph via topological sort and seeds realistic, referentially intact synthetic data.

The result is a lightweight, disposable local database that behaves like production and spins up in seconds.

## Features

* **⚡ Fast Local Provisioning:** Goes from zero to an active, seeded database in as little as ~9 seconds (depending on schema size and local Docker image cache).
* **🔒 Read-Only by Design:** Only ever executes `SELECT` statements against your source database, keeping production untouched.
* **🧠 Relational Intelligence:** Automatically resolves foreign keys and seeds required upstream parent records in valid dependency order.
* **🧬 Schema Fidelity:** Replicates constraints, indexes, views, functions, and stored procedures.
* **🎲 Contextual Generation:** Uses heuristic matchers via **Bogus** (email, name, address, phone) to generate realistic mock data instead of random strings.
* **🐳 Docker Native:** Runs in ephemeral local containers so you don't need database server engines installed on your workstation.
* **💻 Cross-Platform:** Native support for Windows, macOS (Apple Silicon & Intel), and Linux.

## Community vs. Pro

| Feature | Community (Free) | Kopi Pro |
| :--- | :---: | :---: |
| **SQL Server & PostgreSQL** | ✅ | ✅ |
| **Docker Container Orchestration** | ✅ | ✅ |
| **Schema Reverse-Engineering** | ✅ | ✅ |
| **Rule-Based Synthetic Data (Bogus)** | ✅ | ✅ |
| **Decaf Mode (In-Flight PII Masking)** | ❌ | ✅ |
| **Zero-Trust Local AI Generation (coming soon)** | ❌ | 🚧 |
| **Deterministic Test Seeding** | ❌ | ✅ |
| **Composite FK & Constraint Resolution** | ❌ | ✅ |
| **Unlimited CI/CD Pipeline Runners** | ❌ | ✅ |
| **Standard Email Support** | ❌ | ✅ |

## Preview: Local AI Orchestration (In Development)

A work-in-progress preview of integrating Microsoft Semantic Kernel and LLamaSharp to run local, offline GGUF models for context-aware synthetic data generation—keeping database schemas off external cloud APIs:

https://github.com/user-attachments/assets/acea1601-ce10-4ce0-b600-43b7032c8071

_Note: This demo was running entirely on the CPU of an Intel Core i7-12600 with 16GB RAM._

## Installation

Kopi runs on Windows, macOS (Apple Silicon & Intel), and Linux.

### Method 1: .NET Global Tool (Recommended)

Requires the [.NET 8+ SDK](https://dotnet.microsoft.com/download).

1. **Install:**
   ```sh
   dotnet tool install --global Kopi
   ```

2. **Update (in the future):**
   ```sh
   dotnet tool update --global Kopi
   ```

#### ⚠️ Troubleshooting: "Command not found" on macOS / Linux

If you install Kopi but running `kopi` gives you a `command not found` error, your .NET tools folder is likely not in your system PATH.

**Fix for macOS (Zsh):**
Run these commands to add the folder to your path:
```sh
echo 'export PATH=$PATH:$HOME/.dotnet/tools' >> ~/.zshrc
source ~/.zshrc
```

**Fix for Linux (Bash):**
```sh
echo 'export PATH=$PATH:$HOME/.dotnet/tools' >> ~/.bashrc
source ~/.bashrc
```

---

### Method 2: Standalone Binary (No SDK Required)

If you do not want to install the .NET SDK, you can download a standalone executable from the [Releases Page](https://github.com/heymickdoc/kopi/releases).

1. Download the zip file matching your OS (e.g., `Kopi-mac-arm64.zip`).
2. Extract the file.
3. Open your terminal in that folder.

#### 🍎 macOS Users: "Unidentified Developer" Warning

On macOS, you may see a "Developer cannot be verified" popup due to Apple's Gatekeeper. To fix this, you must remove the quarantine flag from the downloaded file:

```sh
# 1. Make it executable
chmod +x Kopi

# 2. Remove the "quarantine" flag
xattr -d com.apple.quarantine Kopi

# 3. Run it
./Kopi up
```

## Quick Start

1. **Install `kopi`** (see above).

2. **Create a config file:** In your project's root, create a `kopi.json` file. This example shows specifying multiple "seed" tables.

   ```json
   {
     "sourceConnectionString": "Server=tcp:your-server.database.windows.net;...",
     "adminPassword": "YourOptionalPassword123!",
     "tables": [
       "Production.Product",
       "Person.Person",
       "Sales.SalesOrderDetail"
     ],
     "settings": {
       "maxRowCount": 100
     }
   }
   ```

   *Note: The `adminPassword` field is optional. If omitted, Kopi will use the default `SuperSecretPassword123!` for local, ephemeral development containers only!*

3. **Run Kopi:** Open your terminal and run:

   ```sh
   kopi up
   ```

4. **Run with flags:** You can use flags to specify a config file path or override the password.

   ```sh
   kopi up -c "./path/to/my-config.json" -p "MySecurePassword!"
   ```

5. **Tear it down when you're done:** To stop and remove the local container, run:

   ```sh
   kopi down
   ```
   _Note: Running `kopi up` again will automatically tear down any existing container before starting a new one._

## How It Works

Kopi builds an in-memory directed acyclic graph (DAG) of your schema and performs a topological sort on foreign key constraints.

When you request a slice for `SalesOrderDetail`, Kopi detects the upstream dependencies (`SalesOrderHeader`, `Customer`, `Product`), recursively traverses parent tables, and populates prerequisite records in valid relational order. This prevents foreign key violations during seeding while isolating only the necessary tables for local execution.

## Issues & Feedback

Kopi is an independent side project in active early development, so external pull requests are not currently open.

Bug reports, unsupported schema patterns, and feature ideas are very welcome:

1. Check existing [GitHub Issues](https://github.com/heymickdoc/kopi/issues) to see if it has already been reported.
2. Open a new issue with a minimal reproduction or sample schema.

_Please open an issue to discuss changes first—unsolicited pull requests may be closed without review._

## License

The Kopi Community Edition and `Kopi.Core` are licensed under the **MIT License**. See the `LICENSE` file for details.