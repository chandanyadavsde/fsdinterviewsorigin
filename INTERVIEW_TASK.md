# Interview Task: NetSuite API Integration

## Overview
You have been provided with a NetSuite configuration file and an endpoint. Your task is to create an Express API that fetches data from NetSuite and stores it in a database.

## Provided Resources

### 1. NetSuite Configuration
- **Location**: `config/netsuite.config.js`
- **Contains**: 
  - OAuth 1.0a authentication setup
  - Configuration object with realm and credentials (from environment variables)
  - `createNetsuiteAuthHeaders()` function for generating OAuth headers

### 2. NetSuite Endpoint
```
https://8300476-sb1.suitetalk.api.netsuite.com/services/rest/record/v1/customrecord_bs_sg_tms_pre_lr_header
```

## Your Task

### Requirements:
1. **Create an Express server** that runs on port 3100
2. **Create an API endpoint** (you can choose the route) that:
   - Fetches data from the provided NetSuite endpoint
   - Uses the OAuth authentication from the config file
   - Stores the fetched data in a database (you can choose MongoDB)
   - Returns appropriate responses

### Questions to Consider:
1. **Database Choice**: Which database would you use and why?
2. **Data Modeling**: How would you structure the database schema to store NetSuite records?
3. **Error Handling**: How would you handle errors from the NetSuite API?
4. **Data Deduplication**: How would you prevent storing duplicate records?
5. **API Design**: What HTTP methods and status codes would you use?
6. **Environment Variables**: What additional environment variables might be needed?

### Evaluation Criteria:
- ✅ Correct implementation of OAuth authentication
- ✅ Successful connection to NetSuite API
- ✅ Proper database setup and schema design
- ✅ Error handling and validation
- ✅ Code organization and best practices
- ✅ Clear API responses

## Environment Variables Needed
Make sure to set up these in your `.env` file:
- `CONSUMER_KEY`
- `CONSUMER_SECRET`
- `TOKEN_ID`
- `TOKEN_SECRET`
- Database connection string (if applicable)

## Time Limit
You have [X] minutes/hours to complete this task.

## Deliverables
1. Working Express API
2. Database schema/model
3. Brief explanation of your approach and design decisions

Good luck!

