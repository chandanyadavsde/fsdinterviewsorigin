# Interview Task: Extended NetSuite API Integration

## Overview
This is an extended version of the NetSuite API integration task with additional requirements for fetching detailed record information.

## Additional Requirements

### Understanding the NetSuite Response Structure

When you hit the main NetSuite endpoint:
```
https://8300476-sb1.suitetalk.api.netsuite.com/services/rest/record/v1/customrecord_bs_sg_tms_pre_lr_header
```

The response contains a list of records, where **each record has an `id`**.

### Fetching Individual Record Details

To get the full details of a specific record, you need to make an additional API call:
```
GET {netsuiteEndpoint}/{id}
```

For example:
```
GET https://8300476-sb1.suitetalk.api.netsuite.com/services/rest/record/v1/customrecord_bs_sg_tms_pre_lr_header/12345
```

This will return the complete details of that specific record.

### Required Field Extraction

From the detailed record response, you need to extract the **`custrecord_bs_sg_pre_lr_hd_billing_party`** field's `refName` value.

## Extended Task Requirements

### Your Task:
1. **Fetch the list of records** from the main NetSuite endpoint
2. **For each record in the list:**
   - Extract the `id`
   - Make a separate API call to `{endpoint}/{id}` to get full details
   - Extract the `custrecord_bs_sg_pre_lr_hd_billing_party.refName` from the detailed response
3. **Store in database:**
   - The `id`
   - The `custrecord_bs_sg_pre_lr_hd_billing_party.refName` value
   - Any other relevant data you think should be stored

### Additional Questions to Consider:

1. **Performance Optimization:**
   - How would you handle fetching details for multiple records efficiently?
   - Would you use sequential requests or parallel requests? Why?
   - How would you handle rate limiting from NetSuite API?

2. **Data Processing:**
   - How would you handle cases where a record doesn't have the `custrecord_bs_sg_pre_lr_hd_billing_party` field?
   - What if the field exists but `refName` is null or empty?
   - How would you handle partial failures (some records succeed, some fail)?

3. **Database Design:**
   - How would you structure your database to store:
     - The list of records with their ids
     - The detailed information including the billing party refName
   - Would you create separate tables/collections or store everything together?

4. **API Design:**
   - Should your API endpoint fetch and store data synchronously or asynchronously?
   - How would you provide feedback to the client about the progress?
   - What if the process takes a long time?

5. **Error Handling:**
   - How would you handle a scenario where:
     - The main endpoint returns 100 records, but 5 of them fail when fetching details?
     - A record's id is invalid or the record was deleted?
     - The NetSuite API returns a 429 (Too Many Requests) error?

6. **Data Consistency:**
   - How would you ensure data consistency if the same API is called multiple times?
   - Should you update existing records or create new ones?
   - How would you track which records have been processed?

### Expected Response Structure

Your API should return information about:
- Total records fetched from the main endpoint
- Number of records successfully processed
- Number of records that failed
- List of `id` and corresponding `custrecord_bs_sg_pre_lr_hd_billing_party.refName` values
- Any errors encountered during the process

### Example Response Format (suggestion):
```json
{
  "summary": {
    "totalRecords": 50,
    "successful": 48,
    "failed": 2
  },
  "data": [
    {
      "id": "12345",
      "billingPartyRefName": "ABC Company",
      "status": "success"
    },
    {
      "id": "12346",
      "billingPartyRefName": "XYZ Corp",
      "status": "success"
    }
  ],
  "errors": [
    {
      "id": "12347",
      "error": "Record not found"
    }
  ]
}
```

## Evaluation Criteria (Extended)

In addition to the basic criteria, you'll be evaluated on:
- ✅ Efficient handling of multiple API calls
- ✅ Proper error handling for partial failures
- ✅ Database design for storing nested/related data
- ✅ Performance optimization strategies
- ✅ Data validation and null handling
- ✅ Clear response structure and error reporting

## Time Consideration

This extended task will require more time. Plan accordingly for:
- Multiple API calls
- Error handling scenarios
- Database design for complex data
- Testing with various edge cases

Good luck!

