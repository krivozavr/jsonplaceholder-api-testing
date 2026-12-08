# API Test Cases

## Project Information

- **API:** JSONPlaceholder
- **Base URL:** https://jsonplaceholder.typicode.com
- **Tool:** Postman
- **Test type:** Manual API Testing, Automated API Testing
- **Total automated assertions:** 69
- **Test execution result:** 69 Passed / 0 Failed

## Test Cases

| ID | Test Scenario | Method | Result |
|---|---|---|---|
| TC-API-001 | Get all posts | GET | PASS |
| TC-API-002 | Verify post object structure and data types | GET | PASS |
| TC-API-003 | Get post by ID | GET | PASS |
| TC-API-004 | Get non-existing post | GET | PASS |
| TC-API-005 | Get post with ID 0 | GET | PASS |
| TC-API-006 | Filter posts by userId | GET | PASS |
| TC-API-007 | Filter posts by userId and ID | GET | PASS |
| TC-API-008 | Sort posts by ID descending | GET | PASS |
| TC-API-009 | Paginate posts | GET | PASS |
| TC-API-010 | Create new post | POST | PASS |
| TC-API-011 | Update post using PUT | PUT | PASS |
| TC-API-012 | Partially update post using PATCH | PATCH | PASS |
| TC-API-013 | Delete post | DELETE | PASS |
| TC-API-014 | Create post with empty body | POST | PASS |
| TC-API-015 | Create post with invalid data types | POST | PASS |
| TC-API-016 | Create post without title | POST | PASS |
| TC-API-017 | Create post without userId | POST | PASS |
| TC-API-018 | Filter posts with invalid userId | GET | PASS |
| TC-API-019 | Filter posts with negative userId | GET | PASS |
| TC-API-020 | Filter posts with zero userId | GET | PASS |
| TC-API-021 | Filter posts without userId parameter | GET | PASS |

## Automated Test Results

All 69 automated assertions passed during the collection run.

- Passed: 69
- Failed: 0

## Important Observations

- JSONPlaceholder accepts POST requests with an empty body.
- JSONPlaceholder accepts values with invalid data types.
- JSONPlaceholder accepts POST requests without title or userId.
- Filtering with invalid, negative, or zero userId returns an empty array with status code 200.
- JSONPlaceholder simulates write operations. Created, updated, and deleted resources are not permanently stored.

## Limitations

This is a training project using a public fake REST API. The observed behavior reflects JSONPlaceholder and should not be treated as a specification for a production API.
