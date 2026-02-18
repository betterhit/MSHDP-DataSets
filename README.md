# MSHDP-DataSets
Benchmark datasets for validating the MSHDP method in heterogeneous cross-project defect prediction research.

## Overview
This repository contains two publicly available and commonly used software defect datasets (PROMISE and JIRA) adopted to verify the effectiveness of the proposed MSHDP method. 

Key characteristics of the datasets:
- Both datasets are based on open-source Java projects with **completely different and non-overlapping project sets**
- Significant differences in feature dimensions, effectively simulating heterogeneous cross-project scenarios
- Focus on cross-project defect prediction (not cross-version prediction), so only one version is randomly selected for each project

## Dataset Details
### 1. PROMISE Dataset
- Contains **20 class-level software metrics** for each included project
- Core benchmark for software defect prediction research

### 2. JIRA Dataset
- A high-quality defect dataset constructed by Yatish et al. (2019)
- Based on Java projects completely independent of the PROMISE projects
- Includes **65 software metrics** for each project (distinct feature dimension from PROMISE)

## Access
Clone this repository to access the datasets:
```bash
git clone https://github.com/betterhit/MSHDP-DataSets.git
