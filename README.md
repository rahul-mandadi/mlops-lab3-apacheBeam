# Apache Beam Lab - Word Count Performance Analysis

**Course**: IE7374 - MLOps, Northeastern University  
**Author**: Rahul Reddy Mandadi

## Overview

This lab explores Apache Beam's distributed processing framework by implementing a word count pipeline and comparing its performance with vanilla Python to understand when distributed systems provide value.

## Modifications from Original Lab

- Added vanilla Python word count implementation
- Added execution time benchmarking for both approaches
- Added performance analysis and MLOps insights

## Dataset

- **Source:** King Lear by William Shakespeare
- **Size:** 153.6 KB
- **Location:** `gs://dataflow-samples/shakespeare/kinglear.txt`

## Results

| Method | Execution Time |
|--------|---------------|
| Apache Beam (DirectRunner) | ~4.7 seconds |
| Vanilla Python | ~0.03 seconds |

**Result:** Python is 141x faster for this small dataset.

## Key Finding

For small datasets, Apache Beam's DirectRunner has significant overhead (worker initialization, serialization, validation checks) that makes vanilla Python faster. This demonstrates a critical MLOps principle: **tool selection must match the problem scale.**

## When to Use Each Approach

| Scenario | Tool | Reason |
|----------|------|--------|
| < 1 GB data | Python/Pandas | Simple, fast in-memory processing |
| Testing pipelines | DirectRunner | Validates Beam logic locally |
| Production (GB-TB) | DataflowRunner/FlinkRunner | Distributed processing, fault tolerance |

## Technologies Used

- Apache Beam (Python SDK)
- DirectRunner (local execution)
- Python 3.x
- Google Colab

## How to Run

1. Open `Apache_Beam_Python.ipynb` in Google Colab
2. Run all cells sequentially
3. Review performance comparison results

## Key Takeaway

Apache Beam is an infrastructure investment for production-scale data processing. Its value emerges with large datasets and production runners, not small local files with DirectRunner.
