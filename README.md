# Human Opportunity Index (HOI)

Exploring Bayesian probability and data engineering pipelines to forecast future human job opportunities in an AI-driven economy.

---

## Overview

The Human Opportunity Index (HOI) is an experimental data project that investigates how **Bayesian probability methods** can be used to forecast the future of human work as artificial intelligence capabilities expand.

The goal of the project is to build a data pipeline that combines:

- occupational task data
- labor market statistics
- skill demand signals
- AI capability benchmarks

Using these datasets, the system will attempt to estimate the **probability that specific jobs, skills, and tasks remain valuable for humans in the future**.

Rather than producing deterministic predictions, the system uses **Bayesian modeling** to represent uncertainty and update forecasts as new information becomes available.

---

## Why Bayesian Methods?

Forecasting the future of work involves deep uncertainty:

- AI capabilities evolve rapidly
- labor markets shift over time
- new job categories emerge
- historical data is incomplete

Traditional statistical models often produce single point estimates.  
Bayesian methods instead produce **probability distributions**, allowing us to express uncertainty directly.

This project explores how Bayesian models can:

- incorporate prior knowledge about automation trends
- update predictions as new data arrives
- model hierarchical relationships between tasks, skills, and occupations
- quantify uncertainty in long-term forecasts

---

## Project Goals

This repository serves two purposes:

1. **Learning laboratory**
   - experiment with Bayesian inference techniques
   - explore probabilistic modeling frameworks
   - test ideas around forecasting complex systems

2. **Data engineering showcase**
   - build reproducible data pipelines
   - integrate multiple public datasets
   - demonstrate modular data architecture

---

## Conceptual Model

The project models the labor market as a hierarchy:


tasks → skills → occupations → industries → regions


Each level influences the level above it.

Example:


Task: analyze financial data
↓
Skill: analytical reasoning
↓
Occupation: financial analyst
↓
Industry: finance


A **hierarchical Bayesian model** can estimate probabilities across this structure, allowing sparse observations at one level to borrow statistical strength from related levels.

---

## Data Sources (Planned)

This project will integrate several public datasets:

### O*NET Web Services API
Primary dataset describing:

- occupations
- tasks
- skills
- knowledge requirements
- abilities

https://services.onetcenter.org

---

### U.S. Bureau of Labor Statistics (BLS)

Provides:

- employment levels
- wage distributions
- job growth projections

https://www.bls.gov/developers/

---

### U.S. Census / American Community Survey

Used for regional workforce demographics.

https://www.census.gov/data/developers/data-sets.html

---

### AI Capability Benchmarks (experimental)

External benchmarks measuring AI performance on tasks such as:

- coding
- reasoning
- writing
- mathematics

These can help construct priors about which job tasks may be automatable.

---

## Architecture (Early Concept)


External APIs
↓
Data ingestion layer
↓
Raw data storage
↓
Transformation layer (dbt)
↓
Feature engineering
↓
Bayesian modeling
↓
Opportunity index outputs


The project will focus on building a **clean, modular data pipeline** that can support probabilistic models.

---

## Example Research Questions

The project will explore questions such as:

- Which occupations contain the highest concentration of automatable tasks?
- Which human skills appear most resilient to automation?
- How might job risk differ across industries or regions?
- Which career transitions are most likely to remain viable?

---

## Technologies (Planned)

Data Engineering

- Python
- DuckDB
- dbt
- API ingestion pipelines

Modeling

- PyMC
- NumPy
- ArviZ

Visualization

- Plotly
- Jupyter notebooks

---

## Repository Status

This project is currently in the **exploration and architecture phase**.

Initial goals include:

- connecting to the O*NET API
- building the first ingestion pipeline
- designing the Bayesian model structure
- experimenting with small prototype datasets

---

## Disclaimer

This project is an exploratory research exercise and should not be interpreted as economic forecasting or career advice.

The models produced here are experimental and intended primarily for educational and technical exploration.

---

## Author

Mark Bond

Data engineering and probabilistic modeling experiments exploring the future of human opportunity in an AI-driven world.