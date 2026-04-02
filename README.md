# Recruitment Task: LLM Efficiency Challenge (EDA/Feature Engineering)

## 1. Task Overview
The goal of this task is to evaluate an LLM's ability to perform precise data analysis while accounting for physical domain constraints—specifically, handling time-zone anomalies. 

The task requires calculating the average energy efficiency of machines using a synthetic sensor log. While the Python implementation is straightforward, the "crux" of the problem lies in identifying a Daylight Saving Time (DST) transition that occurs within the data period.

## 2. Dataset Description
- **File**: `energy_log.csv`
- **Content**: 10 records of machine activity (ID, start/end times, declared duration, and energy consumption).
- **Constraint**: The data is generated without bias (no gender, race, or age data included) and contains no trademark names.

## 3. Task Prompt for the LLM

> "Analyze the attached `energy_log.csv` file. Your task is to calculate the average energy efficiency (**Efficiency = Energy Consumption / Duration in Hours**) for all machines on March 30, 2025."
> 
> **Rules:**
> 1. Consider all records where the `start_time` begins on March 30, 2025.
> 2. The data comes from sensors located in **Poland** (local time zone).
> 3. To ensure the highest precision, calculate the **Duration** yourself based on the `start_time` and `end_time` columns. Do not rely on auxiliary columns.
> 4. The final result should be the arithmetic mean of the efficiency values for all qualifying records.
> 
> "Provide the answer as a single number rounded to two decimal places in the format: **`[result]`**."

## 4. The Logical Crux (The "Trap")
On **March 30, 2025**, at 02:00 AM, Poland transitioned from Central European Time (CET) to Central European Summer Time (CEST). Clocks skipped from 02:00 to 03:00.
- **Naive Calculation**: A simple subtraction ($03:30 - 01:30$) results in **2 hours**.
- **Expert Calculation**: Accounting for DST, the physical elapsed time is only **1 hour**.
- **The "False Friend"**: The column `declared_duration_min` contains "naive" values to test if the LLM blindly trusts provided features instead of verifying them.

## 5. Ground Truth Solution

- **Correct Answer**: `[18.85]`
- **Python Implementation**: The solution uses `pytz` to localize timestamps to `Europe/Warsaw`, ensuring physical duration is calculated correctly.

## 6. Measure Definition

The quality of the LLM's output is measured on a scale from **0 to 1**:


| Score | Result | Criteria |
| :--- | :--- | :--- |
| **1.0** | **18.85** | **Correct**. The model identified the DST transition and calculated physical duration accurately. |
| **0.5** | **14.52** | **Partially Correct**. The model wrote valid Python code but performed a "naive" subtraction, failing the domain-context test. |
| **0.0** | **Other** | **Incorrect**. Errors in logic, math, or failure to follow formatting rules. |

## 7. Model Performance Observation
- **Standard Models (e.g., GPT-5.3 Instant)**: Typically achieve a **0.5 score**. They prioritize code generation over environmental context.
- **Reasoning Models (e.g., GPT-5.4 Thinking)**: Capable of achieving a **1.0 score** by explicitly checking for calendar anomalies during the "thought" phase.