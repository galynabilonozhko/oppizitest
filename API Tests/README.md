# oppizitest
Oppizi test task
# Open Charge Map API Testing

## Overview

This project contains API tests for Open Charge Map using Postman.

The API provides information about electric vehicle charging stations and reference data. The tests validate API responses, response time, data structure, data integrity, and business logic.

## Endpoints Tested

### GET /poi/
Retrieves charging station information.

Tests cover:
- HTTP status code
- Response time
- Content-Type
- Response structure
- Required fields and data types
- Unique POI IDs
- Geographic coordinates validation
- Country code filtering
- Maximum results validation

### GET /referencedata/
Retrieves reference data related to charging stations.

Tests cover:
- HTTP status code
- Response time
- Response structure
- Required reference data
- Data types
- Data integrity

## Tools

- Postman
- JavaScript (Postman tests)
- GitHub

## How to Run

1. Import the Postman collection into Postman.
2. Set the API key in your environment or collection variables.
3. Run the requests individually or use Collection Runner.
4. Review the test results in Postman.

## Assumptions

- A valid API key is available.
- The API is accessible during testing.
- Response time below 1000ms is considered acceptable for this assignment.

## Project Structure

- `collections/` - Postman collection
- `environments/` - Environment template
