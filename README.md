# Order Integration API

## Problem
Many companies need to receive orders from external systems, validate the data,
transform it to an internal format, and forward it to another system.

## Solution
This MuleSoft application exposes a REST API that receives orders, validates required
fields, transforms the data using DataWeave, and sends the result to an external endpoint.
It includes proper error handling and logging.

## Tech Stack
- MuleSoft (Mule 4)
- REST APIs
- DataWeave
- HTTP Listener / Request

## Key Features
- Input validation
- Data transformation
- External API integration
- Error handling
- Structured logging
