# Databricks Job Clusters Quota Check

This repository contains a Databricks notebook that helps identify job clusters that were configured to autoscale, but could not add the expected number of workers because of Azure quota or capacity limits.

The main symptom is a job run that completes successfully, but takes much longer than expected because the cluster continued running with fewer workers than configured.

## Notebook

[Cluster Job Upsize Failures Analysis](Cluster%20Job%20Upsize%20Failures%20Analysis.ipynb)

The notebook  checks job cluster event logs from the current workspace, and reports clusters where scale-up attempts failed or where the actual worker count stayed below the expected autoscaling configuration.

## Problem This Detects

Databricks job clusters can silently run slower during peak periods when multiple jobs try to start or scale at the same time and the workspace or subscription hits an Azure quota limit.

## How To Run

1. Import or sync the notebook into your Databricks workspace.
2. Attach it to a cluster that can call the Databricks workspace SDK.
3. Run all cells.
4. Review the output table for affected job runs and clusters.


## Expected Output

The result should be a table with one row per affected run or cluster.

## Limitations

- Cluster event availability can be limited by Databricks retention behavior.
- The check depends on the permissions of the user or service principal running the notebook.
- The check is limited to a worspace where executed
- Event message formats can vary by cloud provider, workspace configuration, and Databricks runtime behavior.
- Some quota issues may only be inferable by correlating job runs, cluster configuration, and task timelines.

