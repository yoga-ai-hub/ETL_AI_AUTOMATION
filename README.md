# AI Automation ETL Pipeline - n8n

## Assignment 7 - Student Enrollment Data Cleaning

This project is an AI-powered ETL automation workflow built using n8n.

## Objective

Clean messy student enrollment data from a CSV file using AI and automatically separate the records based on conditions.

## Tools Used

- n8n
- OpenAI LLM
- JavaScript Code Node
- CSV File Processing

## Workflow Steps

1. Upload student enrollment CSV file
2. Check uploaded file using Switch node
3. Extract CSV data
4. Process each row using Loop Over Items
5. Clean student data using Basic LLM Chain
6. Parse AI response using JavaScript Code Node
7. Apply City filter using IF node
8. Apply Email validation filter using IF node
9. Generate final CSV output files

## AI Cleaning Rules

- Convert Name into Title Case
- Validate Email
- Fix missing Phone numbers
- Standardize Course names
- Convert Fee Paid values
- Clean City names
- Format Enrollment Date

## Output Files

The workflow generates:

1. chennai_valid_email.csv
2. chennai_invalid_email.csv
3. other_valid_email.csv
4. other_invalid_email.csv

## Workflow

The n8n workflow JSON file is included in this repository.

## Status

Completed successfully.
