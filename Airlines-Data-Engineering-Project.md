## Overview

This project simulates a comprehensive airline booking system dataset and builds a scalable data pipeline for ingestion, storage, and analysis using Databricks Delta Lake.

The dataset includes realistic flight, booking, passenger, airport, and flight status data covering multiple scenarios such as delays, cancellations, multiple layovers, and passenger behavior.

---

## Dataset Description

The project dataset consists of the following key tables:

- **airports**: Details of domestic and international airports with geo-location and timezone information.
- **flights**: Flight schedules including origin, destination, aircraft type, stops, and flight status.
- **bookings**: Passenger bookings with seat class, ticket prices, payment methods, baggage info, and flight status details.
- **passengers**: Passenger demographics, frequent flyer status, and travel patterns.
- **flight_status_history**: Historical status events for flights capturing delays, cancellations, and operational notes.

---

## Data Generation

- Synthetic data generation scripts create realistic data for:
  - 1 million+ bookings
  - 2000+ flights
  - 100+ airports
  - 10,000+ passengers
- Scenarios include:
  - Non-stop and multi-leg flights
  - Delayed, cancelled, and on-time flights
  - Passenger no-shows and upgrades
  - Multiple layovers and weather conditions

---

## Architecture & Technologies

- Data stored and managed in **Databricks Delta Lake** for ACID transactions and scalable querying.
- Data ingestion via **PySpark** scripts that:
  - Load raw CSVs from data volumes
  - Convert and write them as Delta tables in a curated schema (`workspace.bronze`)
- Schema design ensures referential integrity among tables (e.g., `bookings.flight_id` references `flights.flight_id`).

---

## Key Features

- Handles complex flight and booking scenarios for robust analytics.
- Enables advanced queries like:
  - Delay pattern analysis by airport and airline
  - Frequent flyer behavior and upgrade trends
  - Real-time flight status tracking via event history
- Supports incremental data loads with idempotent writes using Delta Lake's ACID properties.

---

## Usage & Next Steps

- Run data generation scripts to populate datasets.
- Use provided PySpark notebooks to ingest and transform data.
- Explore tables using SQL for business intelligence and reporting.
- Extend pipeline with real-time streaming or ML models for predictive insights.

---

## Contributors

- Your Name(s)
- Contact information (optional)

---

## License

Specify your project license if applicable.
