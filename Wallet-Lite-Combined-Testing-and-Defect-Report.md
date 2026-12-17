# Wallet-Lite Combined Testing and Defect Report

| Source File | Original Line No. | Original Content |
|---|---:|---|
| Defect Report | 1 | Test Case 10: Register Customer with Short Password |
| Defect Report | 3 | test ID: 7fc035 |
| Defect Report | 4 | Short Title: Registration with Password Below Minimum Length |
| Defect Report | 5 | Pre-condition: Valid Base URL and API key are configured in Postman. |
| Defect Report | 6 | Steps: Send a POST request to `/auth/register` with a 5-character password. |
| Defect Report | 7 | Expected Status Code: 400 Bad Request |
| Defect Report | 8 | Actual Status Code: 201 Created |
| Defect Report | 9 | Expected Result: The API should reject the registration request because the password contains fewer than 6 characters. |
| Defect Report | 10 | Actual Result: The API successfully created a customer account with a 5-character password. |
| Defect Report | 11 | Verdict: Fail |
| Defect Report | 13 |  Test Case 11: Registration with Invalid Phone Number |
| Defect Report | 15 | Test ID: 5ea447 |
| Defect Report | 16 | Short Title: Register Customer with Invalid Phone Number |
| Defect Report | 17 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| Defect Report | 18 | Steps: |
| Defect Report | 19 |   1. Open the `10 - Register Customer (Invalid Phone)` request. |
| Defect Report | 20 |   2. Select `POST /auth/register`. |
| Defect Report | 21 |   3. Provide valid name, unique email, password, and PIN. |
| Defect Report | 22 |   4. Enter an invalid phone number: `02123456789`. |
| Defect Report | 23 |   5. Set the role to `customer`. |
| Defect Report | 24 |   6. Send the request. |
| Defect Report | 26 | Expected Status Code: 400 Bad Request |
| Defect Report | 27 | Actual Status Code: 201 Created |
| Defect Report | 28 | Expected Result: The API should reject the registration request because the phone number does not follow the documented Bangladeshi mobile number format. |
| Defect Report | 29 | Actual Result: The API accepted the invalid phone number and returned `201 Created`, indicating successful customer registration. |
| Defect Report | 30 | Verdict: Fail |
| Defect Report | 34 | ### Defect ID: bb796 |
| Defect Report | 36 | Title:Unauthorized Merchant Can View Another User's Transaction |
| Defect Report | 37 | Steps to Reproduce: |
| Defect Report | 38 | 1. Login using a Merchant account. |
| Defect Report | 39 | 2. Save the merchant token. |
| Defect Report | 40 | 3. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a`. |
| Defect Report | 41 | 4. Check the response status and transaction details. |
| Defect Report | 42 | Expected Result: |
| Defect Report | 43 | The API should return `403 Forbidden` because the merchant is neither the sender nor the receiver of the transaction. |
| Defect Report | 44 | Actual Result: |
| Defect Report | 45 | The API returned `200 OK` and exposed the transaction details, including transaction type, amount, sender ID, receiver ID, and timeline. |
| Defect Report | 46 | Related Test Case: 44 |
| Defect Report | 47 | Verdict:FAIL |
| Defect Report | 50 | Unauthorized Timeline Access |
| Defect Report | 51 | Affected Endpoint:`GET /transactions/:id/timeline` |
| Defect Report | 52 | Expected Result:The API should return `403 Forbidden` when an unauthorized user requests another user's transaction timeline. |
| Defect Report | 53 | Actual Result: The API returned `200 OK` and exposed the transaction timeline, including event, actor ID, actor role, and timestamp. |
| Defect Report | 54 | Related Test Case: 45 |
| Defect Report | 55 | Verdict:FAIL |
| Defect Report | 58 | Defect ID: 73b1fe |
| Defect Report | 59 | Title:Internal Server Error When Customer Requests Transaction Timeline |
| Defect Report | 60 | Affected Endpoint:`GET /transactions/:id/timeline` |
| Defect Report | 61 | Steps to Reproduce: |
| Defect Report | 62 | 1. Login using the Customer account that received the transaction. |
| Defect Report | 63 | 2. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a/timeline`. |
| Defect Report | 64 | 3. Check the response. |
| Defect Report | 65 | Expected Result: |
| Defect Report | 66 | The API should return `200 OK` with the transaction timeline. |
| Defect Report | 67 | Actual Result: |
| Defect Report | 68 | The API returned `500 Internal Server Error`. |
| Defect Report | 69 | Verdict:FAIL |
| Defect Report | 72 | Defect ID: 23bfdf |
| Defect Report | 73 | Title: Internal Server Error for Invalid Wallet Statement Filter Field |
| Defect Report | 74 | Severity: Medium |
| Defect Report | 75 | Affected Endpoint:`GET /wallet/statement` |
| Defect Report | 76 | Steps to Reproduce: |
| Defect Report | 77 | 1. Login using a valid Customer account. |
| Defect Report | 78 | 2. Send a GET request to `/wallet/statement`. |
| Defect Report | 79 | 3. Set `filter_field=invalidField`. |
| Defect Report | 80 | 4. Set `filter_value=test`. |
| Defect Report | 81 | 5. Check the response. |
| Defect Report | 82 | Expected Result: |
| Defect Report | 83 | The API should return `400 Bad Request` for an invalid filter field. |
| Defect Report | 84 | Actual Result: |
| Defect Report | 85 | The API returned `500 Internal Server Error`. |
| Defect Report | 86 | Related Test Case:50 |
| Defect Report | 87 | Verdict:FAIL |
| Defect Report | 91 | Request    72 - Get Transactions (Invalid Filter Field) |
| Defect Report | 92 | Expected Status    400 |
| Defect Report | 93 | Actual Status    500 |
| Defect Report | 94 | Expected    Invalid filter field error |
| Defect Report | 95 | Actual    Internal server error |
| Defect Report | 96 | Request ID    e09f42e0-2fd0-4e3b-b51b-d52ee5856540 |
| Defect Report | 97 | Test Case ID     856540 |
| Defect Report | 98 | Test Results    1/2 Passed |
| Defect Report | 99 | Verdict    FAIL |
| Defect Report | 104 | Request    76 - Get Transaction by ID (Merchant Account) |
| Defect Report | 105 | Expected Status    403 |
| Defect Report | 106 | Actual Status    200 OK |
| Defect Report | 107 | Expected    Permission denied |
| Defect Report | 108 | Actual    Transaction details returned |
| Defect Report | 109 | Ledger Entries    Empty array |
| Defect Report | 110 | Timeline    1 event |
| Defect Report | 111 | Request ID    156b60e8-534c-4b21-8acf-569589d6f292 |
| Defect Report | 112 | Test Case ID  d6f292 |
| Defect Report | 113 | Test Results    0/2 |
| Defect Report | 117 | Request    79 - Get Transaction Timeline (Merchant Account) |
| Defect Report | 118 | Expected Status    403 |
| Defect Report | 119 | Actual Status    200 OK |
| Defect Report | 120 | Actual Response    Timeline returned |
| Defect Report | 121 | Test Results    0/2 |
| Defect Report | 122 | Verdict    FAIL |
| Defect Report | 125 | Request    88 - Get Transactions (Admin Account, Invalid Filter Field) |
| Defect Report | 126 | Expected Status    400 |
| Defect Report | 127 | Actual Status    500 |
| Defect Report | 128 | Actual Error    Internal server error |
| Defect Report | 129 | Request ID    1e3721ad-ca43-469d-96c6-436d52c73298 |
| Defect Report | 130 | Test Case ID     c73298 |
| Defect Report | 131 | Test Results    1/2 Passed |
| Defect Report | 132 | Verdict    FAIL |
| Defect Report | 136 | Request    93 - Get Transactions (Agent Account, Invalid Filter Field) |
| Defect Report | 137 | Expected Status    400 |
| Defect Report | 138 | Actual Status    500 |
| Defect Report | 139 | Actual Error    Internal server error |
| Defect Report | 140 | Request ID    09093b32-a9f0-4586-ab75-fd9b4fcebaa2 |
| Defect Report | 141 | Test Case ID     cebaa2 |
| Defect Report | 142 | Test Results    1/2 Passed |
| Defect Report | 143 | Verdict    FAIL |
| Defect Report | 146 | Request    100 - Get Transactions (Merchant Account, Invalid Filter Field) |
| Defect Report | 147 | Expected Status    400 |
| Defect Report | 148 | Actual Status    500 |
| Defect Report | 149 | Actual Error    Internal server error |
| Defect Report | 150 | Request ID    b89d9e02-0d35-4698-9132-b2d08c752494 |
| Defect Report | 151 | Test Case ID     752494 |
| Defect Report | 152 | Test Results    1/2 Passed |
| Defect Report | 153 | Verdict    FAIL |
| Defect Report | 156 | Request    105 - Get Transaction by ID (Unauthorized Merchant Access) |
| Defect Report | 157 | Expected Status    403 |
| Defect Report | 158 | Actual Status    200 OK |
| Defect Report | 159 | Expected Result    Access denied |
| Defect Report | 160 | Actual Result    Transaction details returned |
| Defect Report | 161 | Request ID    9c738e87-6a8e-4de8-9323-151106268dc8 |
| Defect Report | 162 | Test Case ID     268dc8 |
| Defect Report | 163 | Test Results    0/2 Passed |
| Defect Report | 164 | Verdict    FAIL |
| Defect Report | 167 | Request    109 - Get Transaction Timeline (Unauthorized Merchant Access) |
| Defect Report | 168 | Expected Status    403 |
| Defect Report | 169 | Actual Status    200 OK |
| Defect Report | 170 | Actual Result    Transaction Timeline returned |
| Defect Report | 171 | Test Results    0/2 Passed |
| Defect Report | 172 | Verdict    FAIL |
| Defect Report | 175 | - Test Case ID: 3b3ccf |
| Defect Report | 176 | - Defect Title: Cash-out API returns 500 for zero amount. |
| Defect Report | 177 | - Severity: Medium |
| Defect Report | 178 | - Expected: 400 Bad Request |
| Defect Report | 179 | - Actual: 500 Internal Server Error |
| Defect Report | 183 | Cash-out (Negative Amount) |
| Defect Report | 184 | Test Case ID: 722a3da |
| Defect Report | 188 | Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| Defect Report | 189 | Test Case ID: dd87c5 |
| Defect Report | 190 | Request ID: 6a788d45-b3c6-48f9-b4ca-28b774dd87c5 |
| Defect Report | 191 | Steps to Reproduce: |
| Defect Report | 192 | 1. Login as a customer. |
| Defect Report | 193 | 2. Send a valid Cash-out request using Idempotency-Key cashout-customer-002. |
| Defect Report | 194 | 3. Note the original transaction ID. |
| Defect Report | 195 | 4. Send the same request again using the same Idempotency-Key. |
| Defect Report | 196 | 5. Observe the response and ledger entries. |
| Defect Report | 197 | Expected Result: The API should return the original transaction response without creating another transaction or deducting additional money. |
| Defect Report | 198 | Actual Result: The API created a new Cash-out transaction with a different transaction ID and deducted the amount and fee again. |
| Defect Report | 199 | Verdict: FAIL |
| Defect Report | 204 | DEF-06: Duplicate Cash-out Transaction Created |
| Defect Report | 205 | Severity: High |
| Defect Report | 206 | Test Case No.: dd87c5 |
| Defect Report | 207 | Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| Defect Report | 208 | Steps to Reproduce: |
| Defect Report | 209 | 1. Login as a customer. |
| Defect Report | 210 | 2. Send a valid Cash-out request with Idempotency-Key `cashout-customer-002`. |
| Defect Report | 211 | 3. Note the original transaction ID. |
| Defect Report | 212 | 4. Send the same request again using the same Idempotency-Key. |
| Defect Report | 213 | 5. Compare the response and wallet ledger entries. |
| Defect Report | 214 | *Expected: |
| Defect Report | 215 | The API should return the original transaction response. No additional transaction or wallet deduction should occur. |
| Defect Report | 216 | Actual: |
| Defect Report | 217 | The API created a new transaction with ID `94906c18-d0d1-4ee2-8287-a2f70d2c14d2` instead of returning the original transaction ID `bf2131c1-7493-4794-9c0b-d57f10174de5`. |
| Defect Report | 218 | An additional 10,000 poisha cash-out amount and 1,000 poisha fee were deducted from the customer wallet. |
| Defect Report | 219 | Verdict: FAIL |
| Defect Report | 223 | Test Case ID: a33423 |
| Defect Report | 224 | Test Title: Get Payment Requests with Invalid Filter Field |
| Defect Report | 225 | Expected Status: 400 |
| Defect Report | 226 | Actual Status: 500 |
| Defect Report | 227 | Actual Result: Internal server error |
| Defect Report | 228 | Verdict: FAIL |
| Defect Report | 231 | ### Test Case: Get Payment Requests Filtered by Status |
| Defect Report | 232 | - Pre-condition: Customer is authenticated. |
| Defect Report | 233 | - Steps: Send GET request to `/payment-requests?filter_field=status&filter_value=pending`. |
| Defect Report | 234 | - Expected Status Code: 200 |
| Defect Report | 235 | - Actual Status Code: 200  |
| Defect Report | 236 | - Actual Result: Payment request with pending status was returned. |
| Defect Report | 237 | - Verdict: PASS  |
| Defect Report | 240 | create Payment Request with Invalid Amount |
| Defect Report | 241 | Test ID    9d1f9e |
| Defect Report | 242 | Input    amount = 0 |
| Defect Report | 243 | Expected    400 Bad Request |
| Defect Report | 244 | Actual    500 Internal Server Error |
| Defect Report | 245 | Verdict    FAIL |
| Defect Report | 248 | Create Payment Request with Negative Amount |
| Defect Report | 249 | Test ID    3b2c5a |
| Defect Report | 250 | Input    amount = -1000 |
| Defect Report | 251 | Expected    400 Bad Request |
| Defect Report | 252 | Actual    500 Internal Server Error |
| Defect Report | 253 | Verdict    FAIL |
| Defect Report | 256 | Test Name    Send Money with Zero Amount |
| Defect Report | 257 | Test ID    282e68 |
| Defect Report | 258 | Input    amount = 0 |
| Defect Report | 259 | Expected    400 Bad Request |
| Defect Report | 260 | Actual    500 Internal Server Error |
| Defect Report | 261 | Verdict    FAIL |
| Defect Report | 263 | Test Name    Send Money with Negative Amount |
| Defect Report | 264 | Test ID    875c6b |
| Defect Report | 265 | Input    amount = -1000 |
| Defect Report | 266 | Expected    400 Bad Request |
| Defect Report | 267 | Actual    500 Internal Server Error |
| Defect Report | 268 | Verdict    FAIL |
| Defect Report | 270 | ### DEF-SM: Send Money Idempotency Failure |
| Defect Report | 271 | - Severity: High |
| Defect Report | 272 | - Test Case:caf97e |
| Defect Report | 273 | - Expected Result: Repeated requests with the same Idempotency-Key should return the original transaction without creating a duplicate. |
| Defect Report | 274 | - Actual Result: A new transaction was created with a different transaction ID, causing duplicate money movement. |
| Defect Report | 278 | Defect Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |
| Defect Report | 279 | Field    Details |
| Defect Report | 280 | Module    Wallet / Wallet Statement |
| Defect Report | 281 | Severity    High (proposed) |
| Defect Report | 282 | Related Test Cases    Request 26 and Request 27 |
| Defect Report | 283 | Wallet API Balance    71450 poisha |
| Defect Report | 284 | Statement Ledger Balance    69450 poisha |
| Defect Report | 285 | Difference    2000 poisha |
| Defect Report | 286 | Evidence: |
| Defect Report | 287 | - Wallet requestId: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf |
| Defect Report | 288 | - Refund transaction ID: 3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| Defect Report | 289 | - Refund ledger entry ID: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
| Defect Report | 292 | Defect ID: DEF-WAL-01 |
| Defect Report | 294 | Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |
| Defect Report | 295 | - Severity: High (proposed) |
| Defect Report | 296 | - Module: Wallet / Wallet Statement |
| Defect Report | 297 | - Expected: Wallet balance and latest ledger balance are same |
| Defect Report | 298 | - Actual: Wallet balance 71450, but ledger balance 69450। |
| Defect Report | 299 | - Difference: 2000 poisha। |
| Defect Report | 300 | - Recheck Result: Issue reproduced. |
| Defect Report | 301 | Evidence: |
| Defect Report | 302 | - First wallet request: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf |
| Defect Report | 303 | - Recheck wallet request: a90de4c0-b290-482a-81ba-74b46f9e9995 |
| Defect Report | 304 | - Refund transaction: 3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| Defect Report | 305 | - Ledger entry: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
| Defect Report | 309 | Field    Result |
| Defect Report | 310 | Expected Status    409 |
| Defect Report | 311 | Actual Status    200 |
| Defect Report | 312 | Previous Status    refunded |
| Defect Report | 313 | Current Status    rejected |
| Defect Report | 314 | Refunded Amount    2000 |
| Defect Report | 315 | Request ID    5726848a-745e-4652-b190-d18a73833bc5 |
| Defect Report | 316 | Test ID    38a33bc5 |
| Defect Report | 318 | ### DEF-01: Dispute Can Be Rejected After It Has Already Been Refunded |
| Defect Report | 320 | **Module:** Disputes   |
| Defect Report | 321 | **Endpoint:** `POST /admin/disputes/:id/resolve`   |
| Defect Report | 322 | **Severity:** High (Proposed)   |
| Defect Report | 323 | **Test Case ID:** `833bc5` |
| Defect Report | 325 | **Precondition:** |
| Defect Report | 326 | - A customer dispute was successfully created. |
| Defect Report | 327 | - Admin moved the dispute from `opened` to `under_review`. |
| Defect Report | 328 | - Admin successfully resolved the dispute with a partial refund. |
| Defect Report | 330 | **Steps to Reproduce:** |
| Defect Report | 331 | 1. Create a dispute for a completed merchant payment. |
| Defect Report | 332 | 2. Admin reviews the dispute. |
| Defect Report | 333 | 3. Admin resolves it using `decision: "refund"` with amount `2000`. |
| Defect Report | 334 | 4. Verify that the dispute status becomes `refunded`. |
| Defect Report | 335 | 5. Send another resolve request for the same dispute using `decision: "reject"`. |
| Defect Report | 337 | **Expected Result:** |
| Defect Report | 339 | The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`). |
| Defect Report | 341 | **Actual Result:** |
| Defect Report | 343 | The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`. |
| Defect Report | 345 | The refunded amount remained `2000` poisha. |
| Defect Report | 347 | **Evidence:** |
| Defect Report | 348 | - Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd` |
| Defect Report | 349 | - Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda` |
| Defect Report | 350 | - Reject Request ID: `5726848a-745e-4652-b190-d18a73833bc5` |
| Defect Report | 351 | - Test Case ID: `833bc5` |
| Defect Report | 353 | **Verdict:** FAIL |
| Defect Report | 355 | **Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute records and refund records. |
| Defect Report | 359 | ### OBS-02: Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute |
| Defect Report | 361 | **Module:** Disputes   |
| Defect Report | 362 | **Endpoint:** `GET /disputes/:id`   |
| Defect Report | 363 | **Severity:** Not Assigned — Requires Further Investigation   |
| Defect Report | 364 | **Test Case ID:** `bdce2e` |
| Defect Report | 366 | **Precondition:** |
| Defect Report | 367 | - A dispute was created and successfully refunded. |
| Defect Report | 368 | - The same dispute was subsequently changed to `rejected` by another admin resolution request. |
| Defect Report | 370 | **Steps to Reproduce:** |
| Defect Report | 371 | 1. Open the dispute details using the customer's token. |
| Defect Report | 372 | 2. Observe the API response. |
| Defect Report | 373 | 3. Retry the same GET request with the same URL and authorization. |
| Defect Report | 375 | **Expected Result:** |
| Defect Report | 377 | The API should return `200 OK` with the current dispute details and status. |
| Defect Report | 379 | **Actual Result:** |
| Defect Report | 381 | - First attempt returned `500 Internal Server Error`. |
| Defect Report | 382 | - Error message: `Internal server error`. |
| Defect Report | 383 | - Retry returned `200 OK`. |
| Defect Report | 384 | - The returned dispute status was `rejected`. |
| Defect Report | 386 | **Evidence:** |
| Defect Report | 387 | - Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd` |
| Defect Report | 388 | - First Request ID: `bc549996-0a5d-4aac-b371-741339bdce2e` |
| Defect Report | 389 | - Test Case ID: `bdce2e` |
| Defect Report | 390 | - Retry Result: `200 OK` |
| Defect Report | 392 | **Verdict:** Inconclusive — Intermittent error observed. |
| Defect Report | 394 | **Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying this as a confirmed defect. |
| Defect Report | 396 | **Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established. |
| Testing Report | 1 | Test Case 1: Health Check |
| Testing Report | 3 |  Test ID: b1a70d |
| Testing Report | 4 |  Short Title: Health Check |
| Testing Report | 5 | re-condition:Postman environment is configured with valid Base URL and API key. |
| Testing Report | 6 | Steps: Send a GET request to `/_internal/health`. |
| Testing Report | 7 | Expected Status Code: 200 OK |
| Testing Report | 8 | Actual Status Code: 200 OK |
| Testing Report | 9 | Verdict: Pass |
| Testing Report | 11 |  Test Case 2: Admin Login |
| Testing Report | 13 | Test ID: 86d98f |
| Testing Report | 14 | Short Title: Admin Login with Valid Credentials |
| Testing Report | 15 | Pre-condition: Valid Admin credentials are available. |
| Testing Report | 16 | Steps: Send a POST request to `/auth/login` with valid Admin email and password. |
| Testing Report | 17 | Expected Status Code: 200 OK |
| Testing Report | 18 | Actual Status Code: 200 OK |
| Testing Report | 19 | Verdict: Pass |
| Testing Report | 21 | Test Case 3: Get Me |
| Testing Report | 23 | Test ID: 2db1cf |
| Testing Report | 24 | Short Title: Get Logged-in User Information |
| Testing Report | 25 | Pre-condition: Admin is successfully logged in and JWT token is available. |
| Testing Report | 26 | Steps: Send a GET request to `/me` with a valid Bearer token. |
| Testing Report | 27 | Expected Status Code: 200 OK |
| Testing Report | 28 | Actual Status Code: 200 OK |
| Testing Report | 29 | Verdict: Pass |
| Testing Report | 31 | Test Case 4: Get Me - Missing Token |
| Testing Report | 33 | Test ID: 65e50c |
| Testing Report | 34 | Short Title: Access User Information Without Token |
| Testing Report | 35 | Pre-condition: Valid Base URL and API key are configured. |
| Testing Report | 36 | Steps: Send a GET request to `/me` without an Authorization header. |
| Testing Report | 37 | Expected Status Code: 401 Unauthorized |
| Testing Report | 38 | Actual Status Code: 401 Unauthorized |
| Testing Report | 39 | Verdict: Pass |
| Testing Report | 41 | Test Case 5: Login - Wrong Password |
| Testing Report | 43 | Test ID: 90bb98 |
| Testing Report | 44 | Short Title: Login with Wrong Password |
| Testing Report | 45 | Pre-condition: Admin email is available. |
| Testing Report | 46 | Steps: Send a POST request to `/auth/login` with the correct email and an incorrect password. |
| Testing Report | 47 | Expected Status Code: 401 Unauthorized |
| Testing Report | 48 | Actual Status Code: 401 Unauthorized |
| Testing Report | 49 | Verdict: Pass |
| Testing Report | 51 | Test Case 6: Login - Missing Password |
| Testing Report | 53 | Test ID: 0ca48f |
| Testing Report | 54 | Short Title: Login Without Password |
| Testing Report | 55 | Pre-condition: Admin email is available. |
| Testing Report | 56 | Steps: Send a POST request to `/auth/login` without the password field. |
| Testing Report | 57 | Expected Status Code: 400 Bad Request |
| Testing Report | 58 | Actual Status Code: 400 Bad Request |
| Testing Report | 59 | Verdict: Pass |
| Testing Report | 61 | Test Case 7: Login - Missing Email |
| Testing Report | 63 | Test ID:5d74d8 |
| Testing Report | 64 | Short Title: Login Without Email |
| Testing Report | 65 | Pre-condition: Admin password is available. |
| Testing Report | 66 | Steps: Send a POST request to `/auth/login` without the email field. |
| Testing Report | 67 | Expected Status Code: 400 Bad Request |
| Testing Report | 68 | Actual Status Code: 400 Bad Request |
| Testing Report | 69 | Verdict: Pass |
| Testing Report | 70 | Test Case 8: Register New Customer |
| Testing Report | 72 | Test ID: 7b009e |
| Testing Report | 73 | Short Title: Register Customer with Valid Information |
| Testing Report | 74 | Pre-condition: Valid Base URL and API key are configured in Postman. |
| Testing Report | 75 | Steps: Send a POST request to `/auth/register` with valid name, unique email, valid phone number, password, PIN and customer role. |
| Testing Report | 76 | Expected Status Code:201 Created |
| Testing Report | 77 | Actual Status Code: 201 Created |
| Testing Report | 78 | Expected Result: A new customer account is created successfully. |
| Testing Report | 79 | Actual Result: Customer Mina Rahman was created with active status and unverified KYC status. |
| Testing Report | 80 | Verdict: Pass |
| Testing Report | 81 | Test Case 9: Register Customer with Missing Password |
| Testing Report | 83 | Test ID: 0e03cd |
| Testing Report | 84 | Short Title: Registration with Missing Password |
| Testing Report | 85 | Pre-condition: Valid Base URL and API key are configured in Postman. |
| Testing Report | 86 | Steps: Send a POST request to `/auth/register` without providing the password field. |
| Testing Report | 87 | Expected Status Code: 400 Bad Request |
| Testing Report | 88 | Actual Status Code: 400 Bad Request |
| Testing Report | 89 | Expected Result: The API should reject the registration request and return a missing required fields error. |
| Testing Report | 90 | Actual Result: The API returned the expected error message: `name, email, phone, password, pin and role are required`. |
| Testing Report | 91 | Verdict: Pass |
| Testing Report | 92 |  Test Case 12: Registration with Invalid Role |
| Testing Report | 94 | Test ID: 9f2ba7 |
| Testing Report | 95 | Short Title: Register User with Invalid Role |
| Testing Report | 96 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| Testing Report | 97 | Steps: |
| Testing Report | 98 |   1. Open the `Register User (Invalid Role)` request. |
| Testing Report | 99 |   2. Select `POST /auth/register`. |
| Testing Report | 100 |   3. Provide valid name, unique email, phone number, password and PIN. |
| Testing Report | 101 |   4. Set the role to `admin`. |
| Testing Report | 102 |   5. Send the request. |
| Testing Report | 103 | Expected Status Code: 400 Bad Request |
| Testing Report | 104 | Actual Status Code: 400 Bad Request |
| Testing Report | 105 | Expected Result: The API should reject the registration because `admin` is not an allowed registration role. |
| Testing Report | 106 | Actual Result: The API returned the error message: `role must be one of customer, agent, merchant`. |
| Testing Report | 107 | Verdict: Pass |
| Testing Report | 108 | Test Case 13: Registration with Invalid PIN |
| Testing Report | 110 | Test ID: 93aaec |
| Testing Report | 111 | Short Title: Register Customer with Invalid PIN |
| Testing Report | 112 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| Testing Report | 113 | Steps: |
| Testing Report | 114 |   1. Open the `Register Customer (Invalid PIN)` request. |
| Testing Report | 115 |   2. Select `POST /auth/register`. |
| Testing Report | 116 |   3. Provide valid name, unique email, phone number and password. |
| Testing Report | 117 |   4. Enter a 4-digit PIN: `1234`. |
| Testing Report | 118 |   5. Set the role to `customer`. |
| Testing Report | 119 |   6. Send the request. |
| Testing Report | 120 | Expected Status Code: 400 Bad Request |
| Testing Report | 121 | Actual Status Code: 400 Bad Request |
| Testing Report | 122 | Expected Result: The API should reject the registration because the PIN must contain exactly 5 digits. |
| Testing Report | 123 | Actual Result: The API returned `PIN must be exactly 5 digits`. |
| Testing Report | 124 | Verdict:Pass |
| Testing Report | 125 | Test Case 14: Registration with Duplicate Email |
| Testing Report | 127 | Test ID:06204a |
| Testing Report | 128 | Short Title: Register Customer with Existing Email |
| Testing Report | 129 | Pre-conditions: A customer account with email `mina20261210@example.com` already exists. |
| Testing Report | 130 | Steps: |
| Testing Report | 131 |   1. Open the `Register Customer (Duplicate Email)` request. |
| Testing Report | 132 |   2. Select `POST /auth/register`. |
| Testing Report | 133 |   3. Enter the previously registered email. |
| Testing Report | 134 |   4. Provide a new valid phone number and other valid registration details. |
| Testing Report | 135 |   5. Send the request. |
| Testing Report | 136 | Expected Status Code: 409 Conflict |
| Testing Report | 137 | Actual Status Code: 409 Conflict |
| Testing Report | 138 | Expected Result: The API should reject registration because the email is already registered. |
| Testing Report | 139 | Actual Result:The API returned `Email already in use`. |
| Testing Report | 140 | Verdict:Pass |
| Testing Report | 142 | Test Case 15: Registration with Duplicate Phone Number |
| Testing Report | 144 | Test ID: `c080bd` |
| Testing Report | 145 | Short Title: Register Customer with Existing Phone Number |
| Testing Report | 146 | Pre-conditions: A customer account with phone number `01987654621` already exists. |
| Testing Report | 147 | Steps: |
| Testing Report | 148 |   1. Open the `14 - Register Customer (Duplicate Phone)` request. |
| Testing Report | 149 |   2. Select `POST /auth/register`. |
| Testing Report | 150 |   3. Enter a new unique email address. |
| Testing Report | 151 |   4. Enter the previously registered phone number. |
| Testing Report | 152 |   5. Provide valid name, password, PIN and role. |
| Testing Report | 153 |   6. Send the request. |
| Testing Report | 154 | Expected Status Code: 409 Conflict |
| Testing Report | 155 | Actual Status Code: 409 Conflict |
| Testing Report | 156 | Expected Result: The API should reject registration because the phone number is already registered. |
| Testing Report | 157 | Actual Result: The API returned `Phone already in use`. |
| Testing Report | 158 | Verdict: Pass |
| Testing Report | 159 |  Test Case 16: Successful Agent Registration |
| Testing Report | 161 | Test ID: `c8a5ef` |
| Testing Report | 162 | Short Title: Register Agent with Valid Data |
| Testing Report | 163 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| Testing Report | 164 | Steps: |
| Testing Report | 165 |   1. Open the `15 - Register Agent (Valid Data)` request. |
| Testing Report | 166 |   2. Select `POST /auth/register`. |
| Testing Report | 167 |   3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN. |
| Testing Report | 168 |   4. Set the role to `agent`. |
| Testing Report | 169 |   5. Send the request. |
| Testing Report | 170 | Expected Status Code: 201 Created |
| Testing Report | 171 | Actual Status Code: 201 Created |
| Testing Report | 172 | Expected Result: The API should successfully register a new agent account. |
| Testing Report | 173 | Actual Result: The API created the agent account and returned role `agent`, status `active` and KYC status `unverified`. |
| Testing Report | 174 | Verdict: Pass |
| Testing Report | 177 |  Test Case 17: Successful Merchant Registration |
| Testing Report | 179 | Test ID: `0a7fc9` |
| Testing Report | 180 | Short Title: Register Merchant with Valid Data |
| Testing Report | 181 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| Testing Report | 182 | Steps: |
| Testing Report | 183 |   1. Open the `16 - Register Merchant (Valid Data)` request. |
| Testing Report | 184 |   2. Select `POST /auth/register`. |
| Testing Report | 185 |   3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN. |
| Testing Report | 186 |   4. Set the role to `merchant`. |
| Testing Report | 187 |   5. Send the request. |
| Testing Report | 188 | Expected Status Code: 201 Created |
| Testing Report | 189 | Actual Status Code: 201 Created |
| Testing Report | 190 | Expected Result:The API should successfully register a new merchant account. |
| Testing Report | 191 | Actual Result:The API created the merchant account and returned role `merchant`, status `active` and KYC status `unverified`. |
| Testing Report | 192 | Verdict: Pass |
| Testing Report | 193 |  Test Case 18: Successful Customer PIN Change |
| Testing Report | 195 | Test ID:61801e |
| Testing Report | 196 | Short Title: Change Customer PIN with Valid Credentials |
| Testing Report | 197 | Pre-conditions: Customer account exists, customer is logged in, and a valid JWT token is configured. |
| Testing Report | 198 | Steps: |
| Testing Report | 199 |   1. Open the ` Change Customer PIN` request. |
| Testing Report | 200 |   2. Select `POST /me/pin`. |
| Testing Report | 201 |   3. Set Authorization type to Bearer Token. |
| Testing Report | 202 |   4. Provide the customer's JWT token. |
| Testing Report | 203 |   5. Enter the correct current PIN: `12345`. |
| Testing Report | 204 |   6. Enter a new 5-digit PIN: `54321`. |
| Testing Report | 205 |   7. Send the request. |
| Testing Report | 206 | Expected Status Code: 200 OK |
| Testing Report | 207 | Actual Status Code: 200 OK |
| Testing Report | 208 | Expected Result: The API should successfully change the customer's PIN and return `{"status":"pin changed"}`. |
| Testing Report | 209 | Actual Result: The API returned `{"status":"pin changed"}`. |
| Testing Report | 210 | Verdict: Pass |
| Testing Report | 212 |   Test Case 19: Change PIN with Incorrect Current PIN |
| Testing Report | 214 | Test ID: `e1d3f8` |
| Testing Report | 215 | Short Title: Change PIN Using Incorrect Current PIN |
| Testing Report | 216 | Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`. |
| Testing Report | 217 | - Steps: |
| Testing Report | 218 |   1. Open the `19 - Change PIN (Incorrect Current PIN)` request. |
| Testing Report | 219 |   2. Select `POST /me/pin`. |
| Testing Report | 220 |   3. Set Authorization type to Bearer Token. |
| Testing Report | 221 |   4. Provide the customer's JWT token. |
| Testing Report | 222 |   5. Enter an incorrect current PIN: `11111`. |
| Testing Report | 223 |   6. Enter a new PIN: `67890`. |
| Testing Report | 224 |   7. Send the request. |
| Testing Report | 225 | Expected Status Code:401 Unauthorized |
| Testing Report | 226 | Actual Status Code: 401 Unauthorized |
| Testing Report | 227 | Expected Result: The API should reject the PIN change request because the current PIN is incorrect. |
| Testing Report | 228 | Actual Result: The API returned `Incorrect PIN`. |
| Testing Report | 229 | Verdict: Pass |
| Testing Report | 230 |  Test Case 20: Change PIN Using Same Current and New PIN |
| Testing Report | 232 | Test ID: `d93bd9` |
| Testing Report | 233 | Short Title: Change PIN with Same Current and New PIN |
| Testing Report | 234 | Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`. |
| Testing Report | 235 | Steps: |
| Testing Report | 236 |   1. Open the `20 - Change PIN (Same Current and New PIN)` request. |
| Testing Report | 237 |   2. Select `POST /me/pin`. |
| Testing Report | 238 |   3. Set Authorization type to Bearer Token. |
| Testing Report | 239 |   4. Provide the customer's JWT token. |
| Testing Report | 240 |   5. Enter the current PIN: `54321`. |
| Testing Report | 241 |   6. Enter the same value as the new PIN: `54321`. |
| Testing Report | 242 |   7. Send the request. |
| Testing Report | 243 | Expected Status Code: 400 Bad Request |
| Testing Report | 244 | Actual Status Code: 400 Bad Request |
| Testing Report | 245 | Expected Result: The API should reject the request because the new PIN must be different from the current PIN. |
| Testing Report | 246 | Actual Result: The API returned `New PIN must be different from the current PIN`. |
| Testing Report | 247 | Verdict: Pass |
| Testing Report | 248 | ### Test Case 21: Change PIN (Invalid New PIN Length) |
| Testing Report | 249 | Test Case ID:    f98b89 |
| Testing Report | 250 | Expected Status:    400 |
| Testing Report | 251 | Actual Status:    400 |
| Testing Report | 252 | Expected Result    PIN must be exactly 5 digits |
| Testing Report | 253 | Actual Result    PIN must be exactly 5 digits |
| Testing Report | 254 | Verdict    :PASS |
| Testing Report | 256 | Test Case 22: Change PIN (Missing New PIN) |
| Testing Report | 257 | Test Case ID    ff8b65 |
| Testing Report | 258 | Test Title    Change PIN (Missing New PIN) |
| Testing Report | 259 | Expected Status Code    400 |
| Testing Report | 260 | Actual Status Code    400 |
| Testing Report | 261 | Expected Result    currentPin and newPin are required |
| Testing Report | 262 | Actual Result    currentPin and newPin are required |
| Testing Report | 263 | Verdict    PASS |
| Testing Report | 265 | Test Case 23: Change PIN (Missing Current PIN) |
| Testing Report | 266 | Test Case ID    ae52ea |
| Testing Report | 267 | Test Title    Change PIN (Missing Current PIN) |
| Testing Report | 268 | Expected Status Code    400 |
| Testing Report | 269 | Actual Status Code    400 |
| Testing Report | 270 | Expected Result    currentPin and newPin are required |
| Testing Report | 271 | Actual Result    currentPin and newPin are required |
| Testing Report | 272 | Verdict    PASS |
| Testing Report | 275 | Test Case 24: Get Customer Wallet |
| Testing Report | 276 | Test Case ID:72a2d810 |
| Testing Report | 277 | Short Title: Retrieve Customer Wallet Details |
| Testing Report | 278 | Pre-conditions: |
| Testing Report | 279 |  Customer is registered. |
| Testing Report | 280 | Customer is logged in with a valid authentication token. |
| Testing Report | 281 | Steps: |
| Testing Report | 282 | 1. Send a GET request to `/wallet`. |
| Testing Report | 283 | 2. Include the customer Bearer token in the Authorization header. |
| Testing Report | 284 | 3. Include the `X-STQA-Key` header. |
| Testing Report | 285 | 4. Send the request. |
| Testing Report | 286 | Expected Status Code: 200 OK |
| Testing Report | 287 | Actual Status Code: 200 OK |
| Testing Report | 288 | Expected Result: |
| Testing Report | 289 | API should successfully return the customer's wallet balance, tier, KYC status, transaction limits, and usage information. |
| Testing Report | 290 | Actual Result: |
| Testing Report | 291 | API successfully returned the customer's wallet information. |
| Testing Report | 292 | - Balance: 0 poisha |
| Testing Report | 293 | - Tier: BASIC |
| Testing Report | 294 | - KYC Status: unverified |
| Testing Report | 295 | - Per Transaction Limit: 500000 poisha |
| Testing Report | 296 | - Daily Limit: 1000000 poisha |
| Testing Report | 297 | - Monthly Limit: 3000000 poisha |
| Testing Report | 298 | - Maximum Balance: 2500000 poisha |
| Testing Report | 299 | - Daily Used: 0 poisha |
| Testing Report | 300 | - Monthly Used: 0 poisha |
| Testing Report | 301 | Verdict: PASS |
| Testing Report | 304 | Test Case 25: Get Customer Wallet (Missing Token) |
| Testing Report | 305 | Test Case ID: 9f3774 |
| Testing Report | 306 | Short Title: Retrieve Customer Wallet Without Authentication |
| Testing Report | 307 | Pre-conditions: |
| Testing Report | 308 | - Customer account is registered. |
| Testing Report | 309 | - No Bearer Token is provided. |
| Testing Report | 310 | Steps: |
| Testing Report | 311 | 1. Send a GET request to `/wallet`. |
| Testing Report | 312 | 2. Set Authorization to No Auth. |
| Testing Report | 313 | 3. Include the `X-STQA-Key` header. |
| Testing Report | 314 | 4. Send the request. |
| Testing Report | 315 | Expected Status Code: 401 Unauthorized |
| Testing Report | 316 | Actual Status Code: 401 Unauthorized |
| Testing Report | 317 | Expected Result: |
| Testing Report | 318 | API should reject the request and return the error message `Missing token`. |
| Testing Report | 319 | Actual Result: |
| Testing Report | 320 | API returned `Missing token` because no authentication token was provided. |
| Testing Report | 321 | Verdict:PASS |
| Testing Report | 324 |  Test Case 26: Get Wallet (Admin Account) |
| Testing Report | 325 |  Test Case ID:f2c789 |
| Testing Report | 326 | Short Title: Access Wallet Using Admin Account |
| Testing Report | 327 | Pre-conditions: |
| Testing Report | 328 | - Admin account is available in the test environment. |
| Testing Report | 329 | - Admin is logged in with a valid authentication token. |
| Testing Report | 330 | Steps: |
| Testing Report | 331 | 1. Send a GET request to `/wallet`. |
| Testing Report | 332 | 2. Set Authorization to Bearer Token. |
| Testing Report | 333 | 3. Provide the Admin authentication token (`{{authToken}}`). |
| Testing Report | 334 | 4. Include the `X-STQA-Key` header. |
| Testing Report | 335 | 5. Send the request. |
| Testing Report | 336 | Expected Status Code: 403 Forbidden |
| Testing Report | 337 | Actual Status Code: 403 Forbidden |
| Testing Report | 338 | Expected Result: |
| Testing Report | 339 | API should reject the Admin account's wallet request and return `Admin accounts do not have a wallet`. |
| Testing Report | 340 | Actual Result: |
| Testing Report | 341 | API returned `Admin accounts do not have a wallet` with HTTP status 403. |
| Testing Report | 342 | Verdict:PASS |
| Testing Report | 345 | Test Case 27: Get Customer Wallet Statement |
| Testing Report | 346 | Short Title: Retrieve Customer Wallet Statement |
| Testing Report | 348 | Pre-conditions: |
| Testing Report | 349 | - Customer is registered. |
| Testing Report | 350 | - Customer is logged in with a valid authentication token. |
| Testing Report | 351 | Steps: |
| Testing Report | 352 | 1. Send a GET request to `/wallet/statement`. |
| Testing Report | 353 | 2. Include the customer Bearer token in the Authorization header. |
| Testing Report | 354 | 3. Include the `X-STQA-Key` header. |
| Testing Report | 355 | 4. Send the request. |
| Testing Report | 357 | Expected Status Code: 200 OK |
| Testing Report | 358 | Actual Status Code: 200 OK |
| Testing Report | 359 | Expected Result: |
| Testing Report | 360 | API should successfully return the customer's wallet ledger entries in an array. |
| Testing Report | 361 | Actual Resul |
| Testing Report | 362 | API returned an empty array (`[]`) with HTTP status 200 OK because no wallet transactions had been recorded. |
| Testing Report | 363 | Verdict: PASS |
| Testing Report | 366 | ### Test Case 28: Get Customer Wallet Statement (Missing Token) |
| Testing Report | 367 | Test Case ID: 0c17c6 |
| Testing Report | 368 | Short Title: Retrieve Customer Wallet Statement Without Authentication |
| Testing Report | 369 | Pre-conditions: |
| Testing Report | 370 | - Customer account is registered. |
| Testing Report | 371 | - No Bearer Token is provided. |
| Testing Report | 372 | Steps: |
| Testing Report | 373 | 1. Send a GET request to `/wallet/statement`. |
| Testing Report | 374 | 2. Set Authorization to No Auth. |
| Testing Report | 375 | 3. Include the `X-STQA-Key` header. |
| Testing Report | 376 | 4. Send the request. |
| Testing Report | 377 | Expected Status Code: 401 Unauthorized |
| Testing Report | 378 | Actual Status Code: 401 Unauthorized |
| Testing Report | 379 | Expected Result: |
| Testing Report | 380 | API should reject the request and return the error message `Missing token`. |
| Testing Report | 381 | Actual Result: |
| Testing Report | 382 | API returned `Missing token` because no authentication token was provided. |
| Testing Report | 383 | Verdict: PASS |
| Testing Report | 386 | Test Case 29: Get Wallet Statement (Admin Account) |
| Testing Report | 387 | - Expected Status: 403 Forbidden |
| Testing Report | 388 | - Actual Status: 403 Forbidden |
| Testing Report | 389 | - Error: Admin accounts do not have a wallet |
| Testing Report | 390 | - Request ID: 7631e081-7aa9-44e4-8e3d-b0e7555c4e38 |
| Testing Report | 391 | - Test Case ID: 5c4e38 |
| Testing Report | 392 | - Verdict: PASS |
| Testing Report | 395 | ### Test Case 30: Get Customer Transactions |
| Testing Report | 396 | Endpoint: GET /transactions |
| Testing Report | 397 | Pre-condition: Customer must be logged in with a valid JWT token. |
| Testing Report | 398 | Steps: |
| Testing Report | 399 | 1. Set the Customer JWT token in the Authorization header. |
| Testing Report | 400 | 2. Send a GET request to `/transactions`. |
| Testing Report | 401 | 3. Check the response status and response body. |
| Testing Report | 402 | Expected Status Code:200 OK |
| Testing Report | 403 | Actual Status Code: 200 OK |
| Testing Report | 404 | Expected Result: The API should return an array containing the transactions in which the customer is involved. |
| Testing Report | 405 | Actual Result: The API returned an empty array `[]` because no transactions were available for this customer. |
| Testing Report | 406 | Verdict:PASS |
| Testing Report | 409 |  Request: 31 - Get Customer Transactions (Missing Token) |
| Testing Report | 410 | - Expected Status: 401 Unauthorized |
| Testing Report | 411 | - Actual Status: 401 Unauthorized |
| Testing Report | 412 | - Error: Missing token |
| Testing Report | 413 | - Test Case ID: 3bd55 |
| Testing Report | 414 | - Verdict: PASS |
| Testing Report | 417 | ### Test Case 32: Get Customer Transactions (Invalid Sort Parameter) |
| Testing Report | 418 | Test Case ID: b51c33 |
| Testing Report | 419 | Endpoint: GET /transactions?sort_by=invalid |
| Testing Report | 420 | Pre-condition: Customer must be logged in with a valid JWT token. |
| Testing Report | 421 | Steps: |
| Testing Report | 422 | 1. Set the Customer JWT token in the Authorization header. |
| Testing Report | 423 | 2. Set the query parameter `sort_by` to `invalid`. |
| Testing Report | 424 | 3. Send a GET request to `/transactions`. |
| Testing Report | 425 | 4. Check the response status and error message. |
| Testing Report | 426 | Expected Status Code: 400 Bad Request |
| Testing Report | 427 | Actual Status Code: 400 Bad Request |
| Testing Report | 428 | Expected Result: The API should reject the invalid sort parameter and return an appropriate error message. |
| Testing Report | 429 | Actual Result:The API returned `"sort_by must be asc or desc"`. |
| Testing Report | 430 | Verdict: PASS |
| Testing Report | 434 | ### Test Case 34: Get Customer Transactions (Valid Sort Parameter) |
| Testing Report | 435 | Endpoint: GET /transactions?sort_by=asc |
| Testing Report | 436 | Pre-condition:** Customer must be logged in with a valid JWT token. |
| Testing Report | 437 | Steps: |
| Testing Report | 438 | 1. Set the Customer JWT token in the Authorization header. |
| Testing Report | 439 | 2. Set the query parameter `sort_by` to `asc`. |
| Testing Report | 440 | 3. Send a GET request to `/transactions`. |
| Testing Report | 441 | 4. Check the response status and response body. |
| Testing Report | 442 | Expected Status Code:200 OK |
| Testing Report | 443 | Actual Status Code: 200 OK |
| Testing Report | 444 | Expected Result: The API should return the customer's transaction list sorted in ascending order. |
| Testing Report | 445 | Actual Result: The API returned an empty array `[]`. No transactions were available for this customer. |
| Testing Report | 446 | Verdict: PASS |
| Testing Report | 449 | Request: 35 - Get Customer Transactions (Valid Filter Field) |
| Testing Report | 450 | - Parameter: filter_field=type, filter_value=send |
| Testing Report | 451 | - Expected Status: 200 OK |
| Testing Report | 452 | - Actual Status: 200 OK |
| Testing Report | 453 | - Response: [] |
| Testing Report | 454 | - Test Results: 3/3 Passed |
| Testing Report | 455 | - Verdict: PASS |
| Testing Report | 458 | - Request: 36 - Get Transactions (Admin Account) |
| Testing Report | 459 | - Expected Status: 200 OK |
| Testing Report | 460 | - Actual Status: 200 OK |
| Testing Report | 461 | - Response: [] |
| Testing Report | 462 | - Test Results: 3/3 Passed |
| Testing Report | 463 | - Verdict: PASS |
| Testing Report | 468 | ### Test Case 37: Load Agent Float |
| Testing Report | 469 | Test Case ID: e19a38 |
| Testing Report | 470 | Endpoint: POST /admin/agents/:id/float |
| Testing Report | 471 | Pre-condition:Admin must be logged in, and the target agent must be registered. |
| Testing Report | 472 | Steps: |
| Testing Report | 473 | 1. Set the Admin JWT token in the Authorization header. |
| Testing Report | 474 | 2. Provide the registered Agent ID in the endpoint URL. |
| Testing Report | 475 | 3. Set the amount to 500000 poisha. |
| Testing Report | 476 | 4. Send a POST request to load the agent's float. |
| Testing Report | 477 | 5. Check the response status and transaction details. |
| Testing Report | 478 | Expected Status Code: 201 Created |
| Testing Report | 479 | Actual Status Code:201 Created |
| Testing Report | 480 | Expected Result:The API should create a float_load transaction and credit the agent's wallet. |
| Testing Report | 481 | Actual Result:The API created a completed float_load transaction for 500000 poisha. |
| Testing Report | 482 | Transaction ID: a3b68fb9-5ddd-47d8-ad57-bcc76c3108ab |
| Testing Report | 483 | Request ID:df5753a1-b681-4845-888f-b9937ee19a38 |
| Testing Report | 484 | Verdict: PASS  |
| Testing Report | 487 | ### Test Case 38: Login Agent |
| Testing Report | 488 | Test Case ID: a1064a |
| Testing Report | 489 | Endpoint: POST /auth/login |
| Testing Report | 490 | Pre-condition:Agent must be registered with valid login credentials. |
| Testing Report | 491 | Steps: |
| Testing Report | 492 | 1. Provide the registered agent email and password. |
| Testing Report | 493 | 2. Send a POST request to `/auth/login`. |
| Testing Report | 494 | 3. Check the response status and token. |
| Testing Report | 495 | Expected Status Code:200 OK |
| Testing Report | 496 | Expected Result:The API should authenticate the agent and return a JWT token. |
| Testing Report | 497 | Actual Result: The API successfully authenticated the agent and returned a JWT token. |
| Testing Report | 498 | Request ID: 9f878609-065a-46dc-823b-0d4a3aa1064a |
| Testing Report | 499 | verdict: PASS  |
| Testing Report | 502 | ### Test Case 39: Agent Cash-in |
| Testing Report | 503 | Test Case ID:bf6a55 |
| Testing Report | 504 | Endpoint:POST /transactions/cash-in |
| Testing Report | 505 | Pre-condition:Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered. |
| Testing Report | 506 | Steps: |
| Testing Report | 507 | 1. Set the Agent JWT token in the Authorization header. |
| Testing Report | 508 | 2. Provide the registered customer's phone number. |
| Testing Report | 509 | 3. Enter the amount as 100000 poisha. |
| Testing Report | 510 | 4. Enter the agent's valid PIN. |
| Testing Report | 511 | 5. Provide an Idempotency-Key header. |
| Testing Report | 512 | 6. Send a POST request to `/transactions/cash-in`. |
| Testing Report | 513 | Expected Status Code:201 Created |
| Testing Report | 514 | Actual Status Code:201 Created |
| Testing Report | 515 | Expected Result:The API should create a completed cash-in transaction, debit the agent's wallet, credit the customer's wallet, and calculate the agent commission. |
| Testing Report | 516 | Actual Result: The API created a completed cash-in transaction for 100000 poisha. The agent received a commission of 500 poisha. |
| Testing Report | 517 | transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a |
| Testing Report | 518 | Request ID:84341b44-e7cf-4c0b-b7bc-af6fe5bf6a55 |
| Testing Report | 519 | Verdict:PASS |
| Testing Report | 523 | ### Test Case 40: Get Transaction by ID |
| Testing Report | 524 | Test Case ID:b8d89e |
| Testing Report | 525 | Endpoint: GET /transactions/:id |
| Testing Report | 526 | Pre-condition: Customer must be logged in, and the transaction must exist and involve that customer. |
| Testing Report | 527 | Steps: |
| Testing Report | 528 | 1. Set the Customer JWT token in the Authorization header. |
| Testing Report | 529 | 2. Provide the valid Transaction ID in the URL. |
| Testing Report | 530 | 3. Send a GET request to `/transactions/:id`. |
| Testing Report | 531 | 4. Check the transaction details, ledger entries, and timeline. |
| Testing Report | 532 | Expected Status Code: 200 OK |
| Testing Report | 533 | Actual Status Code:200 OK |
| Testing Report | 534 | Expected Result: The API should return the full transaction object with ledger entries visible to the requester and a chronological timeline. |
| Testing Report | 535 | Actual Result: The API returned the completed cash-in transaction with one customer ledger entry and one timeline event. |
| Testing Report | 536 | Transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a |
| Testing Report | 537 | Request ID:84d8342-bd6f-49ce-bd3f-df19f4b8d89e |
| Testing Report | 538 | Verdict:PASS  |
| Testing Report | 542 | Request    Get Transaction by ID (Missing Token) |
| Testing Report | 543 | Expected Status    401 |
| Testing Report | 544 | Actual Status    401 |
| Testing Report | 545 | Error    Missing token |
| Testing Report | 546 | Test Case ID b413f8 |
| Testing Report | 547 | Verdict    PASS |
| Testing Report | 548 | Request ID: cd0b6d11-9a38-460a-838c-15d2e7b413f8 |
| Testing Report | 552 | Folder    - Wallet |
| Testing Report | 553 | Request     - Get Transaction by ID (Not Found) |
| Testing Report | 554 | Expected Status    404 |
| Testing Report | 555 | Actual Status    404 |
| Testing Report | 556 | Error    Transaction not found |
| Testing Report | 557 | Request ID    33759ee9-36dd-4c34-9f5c-f309a77db4f3 |
| Testing Report | 558 | Test Case ID 7db4f3 |
| Testing Report | 559 | Verdict    PASS |
| Testing Report | 561 | Folder    02 - Authentication |
| Testing Report | 562 | Request    43 - Login Merchant |
| Testing Report | 563 | Expected Status    200 |
| Testing Report | 564 | Actual Status    200 |
| Testing Report | 565 | Request ID    52841ea4-61d3-4f9c-b94a-2e3f47b4cb93 |
| Testing Report | 566 | Test Case ID b4cb93 |
| Testing Report | 567 | Token Variable    merchantToken |
| Testing Report | 570 | Folder    03 - Wallet |
| Testing Report | 571 | Request    47 - Get Transaction Timeline (Admin Account) |
| Testing Report | 572 | Expected Status    200 |
| Testing Report | 573 | Actual Status    200 OK |
| Testing Report | 574 | Response    Timeline array |
| Testing Report | 575 | Event    completed |
| Testing Report | 576 | Test Results    Passed |
| Testing Report | 577 | Verdict    PASS |
| Testing Report | 580 | Test Case 48: Get Transaction Timeline (Not Found) |
| Testing Report | 581 | Test Case ID:1c5627 |
| Testing Report | 582 | Pre-condition:Customer is logged in with a valid token. |
| Testing Report | 583 | Steps: |
| Testing Report | 584 | 1. Send a GET request to `/transactions/00000000-0000-0000-0000-000000000000/timeline`. |
| Testing Report | 585 | 2. Include the customer Bearer token and X-STQA-Key header. |
| Testing Report | 586 | Expected Status Code:404 |
| Testing Report | 587 | Actual Status Code:404 |
| Testing Report | 588 | Expected Result: Transaction not found error. |
| Testing Report | 589 | Actual Result:Transaction not found. |
| Testing Report | 590 | Verdict:PASS |
| Testing Report | 593 | Folder    03 - Wallet |
| Testing Report | 594 | Request    49 - Get Wallet Statement (Filter by Transaction ID) |
| Testing Report | 595 | Expected Status    200 |
| Testing Report | 596 | Actual Status    200 OK |
| Testing Report | 597 | Transaction Type    cash_in |
| Testing Report | 598 | Direction    credit |
| Testing Report | 599 | Amount    100000 poisha |
| Testing Report | 600 | Test Results    3/3 Passed |
| Testing Report | 601 | Verdict    PASS |
| Testing Report | 604 | Request    Get Wallet Statement (Valid Sort Parameter) |
| Testing Report | 605 | Expected Status    200 |
| Testing Report | 606 | Actual Response    Ledger Entry Array |
| Testing Report | 607 | Sorting    Ascending (asc) |
| Testing Report | 608 | Verdict    200 OK  |
| Testing Report | 611 | Folder    03 - Wallet |
| Testing Report | 612 | Request    52 - Get Wallet Statement (Invalid Sort Parameter) |
| Testing Report | 613 | Expected Status    400 |
| Testing Report | 614 | Actual Status    400 Bad Request |
| Testing Report | 615 | Error    sort_by must be asc or desc |
| Testing Report | 616 | Request ID    9ba495d9-95c3-4d57-88f5-70ae0d9a13e5 |
| Testing Report | 617 | Test Case ID     9a13e5 |
| Testing Report | 618 | Test Results    2/2 Passed |
| Testing Report | 619 | Verdict    PASS |
| Testing Report | 622 | Folder    03 - Wallet |
| Testing Report | 623 | Request    53 - Get Wallet Statement (Missing Filter Value) |
| Testing Report | 624 | Expected Status    400 |
| Testing Report | 625 | Actual Status    400 Bad Request |
| Testing Report | 626 | Error    filter_field and filter_value must be provided together |
| Testing Report | 627 | Request ID    f994ce60-e2a0-444b-8bfe-0b19178f9e41 |
| Testing Report | 628 | Test Case ID 8f9e41 |
| Testing Report | 629 | Test Results    2/2 Passed |
| Testing Report | 630 | Verdict    PASS |
| Testing Report | 633 | Folder    03 - Wallet |
| Testing Report | 634 | Request    54 - Get Wallet Statement (Descending Sort) |
| Testing Report | 635 | Expected Status    200 |
| Testing Report | 636 | Actual Status    Response Array |
| Testing Report | 637 | Sort Parameter    desc |
| Testing Report | 638 | Verdict    Status 200 ok  |
| Testing Report | 641 | older    03 - Wallet |
| Testing Report | 642 | Request    55 - Get Wallet Statement (Invalid Filter Value) |
| Testing Report | 643 | Expected Status    200 |
| Testing Report | 644 | Expected Response    Empty Array [] |
| Testing Report | 645 | Verdict    PASS |
| Testing Report | 648 | Folder    03 - Wallet |
| Testing Report | 649 | Request    56 - Get Wallet Statement (Admin Account) |
| Testing Report | 650 | Expected Status    403 |
| Testing Report | 651 | Actual Status    403 Forbidden |
| Testing Report | 652 | Error    Admin accounts do not have a wallet |
| Testing Report | 653 | Request ID    ba2f67c6-c0db-4e31-a70b-d2e7f81fce4c |
| Testing Report | 654 | Test Case ID     1fce4c |
| Testing Report | 655 | Test Results    2/2 Passed |
| Testing Report | 656 | Verdict    PASS |
| Testing Report | 659 | Field    Result |
| Testing Report | 660 | Folder    03 - Wallet |
| Testing Report | 661 | Request    57 - Get Customer Wallet (After Cash-in) |
| Testing Report | 662 | Expected Status    200 |
| Testing Report | 663 | Actual Status    200 OK |
| Testing Report | 664 | Customer Balance    100000 poisha |
| Testing Report | 665 | Tier    BASIC |
| Testing Report | 666 | KYC Status    unverified |
| Testing Report | 667 | Daily Usage    0 |
| Testing Report | 668 | Monthly Usage    0 |
| Testing Report | 669 | Request ID    a156e2cb-68b2-4ce7-ae28-5a16eb12f4a2 |
| Testing Report | 670 | Test Case ID 12f4a2 |
| Testing Report | 671 | Verdict pass |
| Testing Report | 673 | Field    Result |
| Testing Report | 674 | Folder    03 - Wallet |
| Testing Report | 675 | Request    58 - Get Customer Wallet (Invalid Token) |
| Testing Report | 676 | Expected Status    401 |
| Testing Report | 677 | Actual Status    401 |
| Testing Report | 678 | Test Results    Passed |
| Testing Report | 679 | Verdict    PASS |
| Testing Report | 680 | id df2f23 |
| Testing Report | 683 | Folder    03 - Wallet |
| Testing Report | 684 | Request    59 - Get Agent Wallet |
| Testing Report | 685 | Expected Status    200 |
| Testing Report | 686 | Actual Status    200 OK |
| Testing Report | 687 | Agent Balance    400500 poisha  |
| Testing Report | 688 | Tier    BASIC |
| Testing Report | 689 | KYC Status    unverified |
| Testing Report | 690 | Max Balance    null |
| Testing Report | 691 | Request ID    2031c965-15d1-4d33-9546-f7fbebc81918 |
| Testing Report | 692 | Test Case ID c81918 |
| Testing Report | 693 | Verdict    PASS |
| Testing Report | 696 | Request    60 - Get Merchant Wallet |
| Testing Report | 697 | Expected Status    200 |
| Testing Report | 698 | Actual Status    200 OK |
| Testing Report | 699 | Merchant Balance    0 poisha  |
| Testing Report | 700 | Tier    BASIC |
| Testing Report | 701 | KYC Status    unverified |
| Testing Report | 702 | Max Balance    null |
| Testing Report | 703 | Request ID    62ffe5b3-41f3-4f22-9c96-351e712b7136 |
| Testing Report | 704 | Test Case ID 2b7136 |
| Testing Report | 705 | Test Results    Passed |
| Testing Report | 706 | Verdict    PASS |
| Testing Report | 708 | Field    Result |
| Testing Report | 709 | Folder    03 - Wallet |
| Testing Report | 710 | Request    61 - Get Wallet Statement (Agent Account) |
| Testing Report | 711 | Expected Status    200 |
| Testing Report | 712 | Actual Status    200  |
| Testing Report | 713 | Ledger Entries    3 |
| Testing Report | 714 | Test Results    3/3 Passed |
| Testing Report | 718 | Request    62 - Get Wallet Statement (Merchant Account) |
| Testing Report | 719 | Expected Status    200 |
| Testing Report | 720 | Actual Status    200 OK |
| Testing Report | 721 | Response    [] |
| Testing Report | 722 | Test Results    3/3 Passed |
| Testing Report | 723 | Verdict    PASS |
| Testing Report | 726 | Folder    03 - Wallet |
| Testing Report | 727 | Request    63 - Get Wallet Statement (Invalid Token) |
| Testing Report | 728 | Expected Status    401 |
| Testing Report | 729 | Actual Status    401 |
| Testing Report | 730 | Actual Error    Missing token |
| Testing Report | 731 | Request ID    716758 |
| Testing Report | 732 | Test Results    2/2 Passed |
| Testing Report | 733 | Verdict    Inconclusive |
| Testing Report | 736 | Request    64 - Get Customer Transactions (After Cash-in) |
| Testing Report | 737 | Expected Status    200 |
| Testing Report | 738 | Actual Status    200 OK |
| Testing Report | 739 | Transaction Type    cash_in |
| Testing Report | 740 | Transaction Status    completed |
| Testing Report | 741 | Amount    100000 poisha  |
| Testing Report | 742 | Fee    0 |
| Testing Report | 743 | Agent Commission    500 poisha  |
| Testing Report | 744 | Test Results    Passed |
| Testing Report | 745 | Verdict    PASS |
| Testing Report | 749 | Request    65 - Get Agent Transactions |
| Testing Report | 750 | Expected Status    200 |
| Testing Report | 751 | Actual Status    200 OK |
| Testing Report | 752 | Total Transactions    2 |
| Testing Report | 753 | Cash-in    100000 poisha |
| Testing Report | 754 | Float Load    500000 poisha |
| Testing Report | 755 | Agent Commission    500 poisha |
| Testing Report | 756 | Test Results    Passed |
| Testing Report | 757 | Verdict    PASS |
| Testing Report | 760 | Request    66 - Get Merchant Transactions |
| Testing Report | 761 | Expected Status    200 |
| Testing Report | 762 | Actual Status    200 OK |
| Testing Report | 763 | Response    Empty Array [] |
| Testing Report | 764 | Test Results    3/3 Passed |
| Testing Report | 765 | Verdict    PASS |
| Testing Report | 769 | Request    67 - Get Transactions (Invalid Sort Parameter) |
| Testing Report | 770 | Expected Status    400 |
| Testing Report | 771 | Actual Status    400 Bad Request |
| Testing Report | 772 | Error    sort_by must be asc or desc |
| Testing Report | 773 | Request ID    d9ea3dd4-562d-4fda-8c9f-99688f798f20 |
| Testing Report | 774 | Test Case ID 988f20 |
| Testing Report | 775 | Test Results    2/2 Passed |
| Testing Report | 776 | Verdict    PASS |
| Testing Report | 780 | Request    68 - Get Transactions (Missing Filter Value) |
| Testing Report | 781 | Expected Status    400 |
| Testing Report | 782 | Actual Status    400 Bad Request |
| Testing Report | 783 | Error    filter_field and filter_value must be provided together |
| Testing Report | 784 | Request ID    ef4cda9f-ae41-4bf3-98bc-af6151f45fcc |
| Testing Report | 785 | Test Case ID  f45fcc |
| Testing Report | 786 | Test Results    2/2 Passed |
| Testing Report | 787 | Verdict    PASS |
| Testing Report | 791 | Field    Result |
| Testing Report | 792 | Folder    03 - Wallet |
| Testing Report | 793 | Request    69 - Get Transactions (Valid Filter Field) |
| Testing Report | 794 | Expected Status    200 |
| Testing Report | 795 | Actual Response    Transaction Array |
| Testing Report | 796 | Transaction Type    cash_in |
| Testing Report | 797 | Transaction Amount    100000 poisha  |
| Testing Report | 798 | Transaction Status    completed |
| Testing Report | 799 | Verdict    PASS |
| Testing Report | 803 | Request    70 - Get Transactions (Valid Descending Sort) |
| Testing Report | 804 | Expected Status    200 |
| Testing Report | 805 | Actual Status    200 |
| Testing Report | 806 | Response    Transaction Array |
| Testing Report | 807 | Sort Parameter    desc |
| Testing Report | 808 | Test Results pass |
| Testing Report | 812 | Request    71 - Get Transactions (Valid Ascending Sort) |
| Testing Report | 813 | Expected Status    200 |
| Testing Report | 814 | Actual Status    200 OK |
| Testing Report | 815 | Sort Parameter    asc |
| Testing Report | 816 | Transaction Type    cash_in |
| Testing Report | 817 | Transaction Status    completed |
| Testing Report | 818 | Test Results    Passed |
| Testing Report | 819 | Verdict    PASS |
| Testing Report | 823 | Request    73 - Get Transactions (Valid Filter by Amount) |
| Testing Report | 824 | Expected Status    200 |
| Testing Report | 825 | Actual Status    200 OK |
| Testing Report | 826 | Filter Field    amount |
| Testing Report | 827 | Filter Value    100000 poisha |
| Testing Report | 828 | Transaction Type    cash_in |
| Testing Report | 829 | Test Results    3/3 Passed |
| Testing Report | 830 | Verdict    PASS |
| Testing Report | 834 | Request    74 - Get Transaction by ID (Customer Account) |
| Testing Report | 835 | Expected Status    200 |
| Testing Report | 836 | Actual Status    200 OK |
| Testing Report | 837 | Transaction Type    cash_in |
| Testing Report | 838 | Transaction Status    completed |
| Testing Report | 839 | Amount    100000 poisha  |
| Testing Report | 840 | Ledger Entries    1 |
| Testing Report | 841 | Timeline Events    1 |
| Testing Report | 842 | Request ID    15b9a6b2-7337-4e45-ae8a-fd63c247e634 |
| Testing Report | 843 | Test Case ID 47e634 |
| Testing Report | 844 | Verdict    PASS |
| Testing Report | 846 | Request    75 - Get Transaction by ID (Agent Account) |
| Testing Report | 847 | Expected Status    200 |
| Testing Report | 848 | Actual Status    200 OK |
| Testing Report | 849 | Transaction Type    cash_in |
| Testing Report | 850 | Amount    100000 poisha |
| Testing Report | 851 | Agent Debit    100000 poisha |
| Testing Report | 852 | Agent Commission    500 poisha |
| Testing Report | 853 | Ledger Entries    2 |
| Testing Report | 854 | Timeline Events    1 |
| Testing Report | 855 | Request ID    d497c953-5221-468c-95da-eaa29d398572 |
| Testing Report | 856 | Test Case ID  398572 |
| Testing Report | 857 | Verdict    PASS |
| Testing Report | 861 | Request    77 - Get Transaction by ID (Admin Account) |
| Testing Report | 862 | Expected Status    200 |
| Testing Report | 863 | Actual Status    200 OK |
| Testing Report | 864 | Transaction Type    cash_in |
| Testing Report | 865 | Transaction Status    completed |
| Testing Report | 866 | Amount    100000 poisha (৳1,000) |
| Testing Report | 867 | Ledger Entries    4 |
| Testing Report | 868 | Timeline Events    1 |
| Testing Report | 869 | Request ID    eee0ab96-d4e9-4ebf-8718-d1bc1588909f |
| Testing Report | 870 | Test Case ID  8909f |
| Testing Report | 871 | Test Results    Passed |
| Testing Report | 872 | Verdict    PASS |
| Testing Report | 875 | Request    78 - Get Transaction Timeline (Agent Account) |
| Testing Report | 876 | Expected Status    200 |
| Testing Report | 877 | Actual Status    200 OK |
| Testing Report | 878 | Timeline Events    1 |
| Testing Report | 879 | Event    completed |
| Testing Report | 880 | Actor Role    agent |
| Testing Report | 881 | Test Results    3/3  |
| Testing Report | 882 | Verdict    PASS |
| Testing Report | 885 | Field    Result |
| Testing Report | 886 | Folder    03 - Wallet |
| Testing Report | 887 | Request    80 - Get Transaction Timeline (Admin Account) |
| Testing Report | 888 | Expected Status    200 |
| Testing Report | 889 | Actual Status    200 OK |
| Testing Report | 890 | Timeline Events    1 |
| Testing Report | 891 | Event    completed |
| Testing Report | 892 | Actor Role    agent |
| Testing Report | 893 | Test Results    3/3 Passed |
| Testing Report | 894 | Verdict    PASS |
| Testing Report | 897 | Request    81 - Get Transaction Timeline (Missing Token) |
| Testing Report | 898 | Expected Status    401 |
| Testing Report | 899 | Actual Status    401 Unauthorized |
| Testing Report | 900 | Error    Missing token |
| Testing Report | 901 | Request ID    fcaaf4c1-a478-46a2-b30f-9175b880d131 |
| Testing Report | 902 | Test Case ID     80d131 |
| Testing Report | 903 | Test Results    Passed |
| Testing Report | 904 | Verdict    PASS |
| Testing Report | 907 | Request    82 - Get Transaction Timeline (Invalid Token) |
| Testing Report | 908 | Expected Status    401 |
| Testing Report | 909 | Actual Status    401 |
| Testing Report | 910 | Actual Error    Missing token |
| Testing Report | 911 | Request ID    da6a8c |
| Testing Report | 912 | Test Results    2/2 Passed |
| Testing Report | 913 | Verdict    Inconclusive |
| Testing Report | 916 | Request    83 - Get Transaction Timeline (Not Found) |
| Testing Report | 917 | Expected Status    404 |
| Testing Report | 918 | Actual Status    404 Not Found |
| Testing Report | 919 | Error    Transaction not found |
| Testing Report | 920 | Request ID    484f7101-01f2-4951-8884-ea0b04c20e72 |
| Testing Report | 921 | Test Case ID     c20e72 |
| Testing Report | 922 | Test Results    2/2 Passed |
| Testing Report | 923 | Verdict    PASS |
| Testing Report | 926 | Request    84 - Get Transactions (Filter by Status) |
| Testing Report | 927 | Expected Status    200 |
| Testing Report | 928 | Actual Status    200 OK |
| Testing Report | 929 | Filter Field    status |
| Testing Report | 930 | Filter Value    completed |
| Testing Report | 931 | Verdict    PASS |
| Testing Report | 934 | Request    85 - Get Transaction by ID (Missing Token) |
| Testing Report | 935 | Expected Status    401 |
| Testing Report | 936 | Actual Status    401 Unauthorized |
| Testing Report | 937 | Error    Missing token |
| Testing Report | 938 | Request ID    6cf06509-d8ec-4a5e-a068-01aae7c18c21 |
| Testing Report | 939 | Test Case ID  c18c21 |
| Testing Report | 940 | Test Results    2/2 Passed |
| Testing Report | 941 | Verdict    PASS |
| Testing Report | 944 | Request    86 - Get Transaction by ID (Invalid Token) |
| Testing Report | 945 | Expected Status    401 |
| Testing Report | 946 | Actual Status    401 |
| Testing Report | 947 | Actual Error    Missing token |
| Testing Report | 948 | Request ID    8b922ca9-e487-44c9-9fcb-c89661acbef5 |
| Testing Report | 949 | Test Results    2/2 Passed |
| Testing Report | 950 | Verdict    Inconclusive |
| Testing Report | 953 | Request    87 - Get Transactions (Admin Account, Filter by Status) |
| Testing Report | 954 | Expected Status    200 |
| Testing Report | 955 | Actual Status    200 OK |
| Testing Report | 956 | Filter Field    status |
| Testing Report | 957 | Filter Value    completed |
| Testing Report | 958 | Total Transactions    2 |
| Testing Report | 959 | Test Results    Passed |
| Testing Report | 960 | Verdict    PASS |
| Testing Report | 962 | Request    89 - Get Transactions (Missing Token) |
| Testing Report | 963 | Expected Status    401 |
| Testing Report | 964 | Actual Status    401 Unauthorized |
| Testing Report | 965 | Error    Missing token |
| Testing Report | 966 | Request ID    cbff37cf-43d8-4bec-9117-dfe3c18adf8e |
| Testing Report | 967 | Test Case ID  18adf8 |
| Testing Report | 968 | Test Results    2/2 Passed |
| Testing Report | 969 | Verdict    PASS |
| Testing Report | 972 | Request    90 - Get Transactions (Invalid Token) |
| Testing Report | 973 | Expected Status    401 |
| Testing Report | 974 | Actual Status    401 Unauthorized |
| Testing Report | 975 | Actual Error    Missing token |
| Testing Report | 976 | Request ID    261127 |
| Testing Report | 977 | Test Results    2/2 Passed |
| Testing Report | 978 | Verdict    Inconclusive |
| Testing Report | 981 | Request    91 - Get Transactions (Agent Account, Filter by Status) |
| Testing Report | 982 | Expected Status    200 |
| Testing Report | 983 | Actual Response    2 transactions |
| Testing Report | 984 | Transaction 1    cash_in – 100000 poisha |
| Testing Report | 985 | Transaction 2    float_load – 500000 poisha |
| Testing Report | 986 | Filter    status=completed |
| Testing Report | 987 | Verdict    Test Results 3/3 |
| Testing Report | 989 | Field    Result |
| Testing Report | 990 | Folder    03 - Wallet |
| Testing Report | 991 | Request    92 - Get Transactions (Agent Account, Invalid Sort Parameter) |
| Testing Report | 992 | Expected Status    400 |
| Testing Report | 993 | Actual Status    400 Bad Request |
| Testing Report | 994 | Error    sort_by must be asc or desc |
| Testing Report | 995 | Request ID    96575e12-ce93-4347-8efe-b9b87418aeff |
| Testing Report | 996 | Test Case ID     18aeff |
| Testing Report | 997 | Test Results    2/2 Passed |
| Testing Report | 998 | Verdict    PASS |
| Testing Report | 1001 | Request    94 - Get Transactions (Agent Account, Valid Sort Parameter) |
| Testing Report | 1002 | Expected Status    200 |
| Testing Report | 1003 | Actual Status    200 OK |
| Testing Report | 1004 | Sort Parameter    asc |
| Testing Report | 1005 | First Transaction    float_load |
| Testing Report | 1006 | Second Transaction    cash_in |
| Testing Report | 1007 | Test Results    Passed |
| Testing Report | 1008 | Verdict    PASS |
| Testing Report | 1011 | Request    95 - Get Transactions (Agent Account, Missing Filter Value) |
| Testing Report | 1012 | Expected Status    400 |
| Testing Report | 1013 | Actual Status    400 Bad Request |
| Testing Report | 1014 | Error    filter_field and filter_value must be provided together |
| Testing Report | 1015 | Request ID    5bbb0508-f202-4a21-9ab5-665809d141c6 |
| Testing Report | 1016 | Test Case ID     d141c6 |
| Testing Report | 1017 | Test Results    2/2 Passed |
| Testing Report | 1018 | Verdict    PASS |
| Testing Report | 1021 | Field    Result |
| Testing Report | 1022 | Folder    03 - Wallet |
| Testing Report | 1023 | Request    96 - Get Transactions (Agent Account, Valid Filter Field) |
| Testing Report | 1024 | Expected Status    200 |
| Testing Report | 1025 | Actual Status    200 OK |
| Testing Report | 1026 | Filter Field    type |
| Testing Report | 1027 | Filter Value    cash_in |
| Testing Report | 1028 | Returned Transactions    1 |
| Testing Report | 1029 | Transaction Type    cash_in |
| Testing Report | 1030 | Verdict    PASS |
| Testing Report | 1033 | Request    97 - Get Transactions (Merchant Account) |
| Testing Report | 1034 | Expected Status    200 |
| Testing Report | 1035 | Actual Status    200 OK |
| Testing Report | 1036 | Test Results    3/3 Passed |
| Testing Report | 1037 | Verdict    PASS |
| Testing Report | 1040 | Request    98 - Get Transactions (Merchant Account, Filter by Status) |
| Testing Report | 1041 | Expected Status    200 |
| Testing Report | 1042 | Actual Status    200 OK |
| Testing Report | 1043 | Filter    status=completed |
| Testing Report | 1044 | Response    Empty Array [] |
| Testing Report | 1045 | Test Results    3/3 Passed |
| Testing Report | 1046 | Verdict    PASS |
| Testing Report | 1049 | Request    99 - Get Transactions (Merchant Account, Invalid Sort Parameter) |
| Testing Report | 1050 | Expected Status    400 |
| Testing Report | 1051 | Actual Status    400 Bad Request |
| Testing Report | 1052 | Error    sort_by must be asc or desc |
| Testing Report | 1053 | Request ID    6b87ff2d-dff5-4dac-831a-2283522aea4f |
| Testing Report | 1054 | Test Case ID      2aea4f |
| Testing Report | 1055 | Verdict    PASS |
| Testing Report | 1058 | Request    101 - Get Transactions (Merchant Account, Missing Token) |
| Testing Report | 1059 | Expected Status    401 |
| Testing Report | 1060 | Actual Status    401 Unauthorized |
| Testing Report | 1061 | Error    Missing token |
| Testing Report | 1062 | Request ID    ee41b914-f6bc-4ca5-a53d-acb1413ad3c5 |
| Testing Report | 1063 | Test Case ID  3ad3c5 |
| Testing Report | 1064 | Test Results    2/2 Passed |
| Testing Report | 1065 | Verdict    PASS |
| Testing Report | 1068 | Request    102 - Get Transactions (Merchant Account, Valid Sort Parameter) |
| Testing Report | 1069 | Expected Status    200 |
| Testing Report | 1070 | Actual Status    200 OK |
| Testing Report | 1071 | Sort Parameter    asc |
| Testing Report | 1072 | Response    Empty Array [] |
| Testing Report | 1073 | Test Results    3/3 Passed |
| Testing Report | 1074 | Verdict    PASS |
| Testing Report | 1077 | Request    104 - Get Transactions (Merchant Account, Valid Filter Field) |
| Testing Report | 1078 | Expected Status    200 |
| Testing Report | 1079 | Actual Status    200 OK |
| Testing Report | 1080 | Filter    type=cash_in |
| Testing Report | 1081 | Response    [] |
| Testing Report | 1082 | Test Results    3/3 Passed |
| Testing Report | 1083 | Verdict    PASS |
| Testing Report | 1086 | Request    106 - Get Transaction by ID (Valid Customer Access) |
| Testing Report | 1087 | Expected Status    200 |
| Testing Report | 1088 | Actual Status    200 OK |
| Testing Report | 1089 | Request ID    593227e6-24ff-4ca7-a148-ce10f8c20f2f |
| Testing Report | 1090 | Test Case ID     c20f2f |
| Testing Report | 1091 | Verdict    PASS |
| Testing Report | 1094 | Request    107 - Get Transaction by ID (Valid Agent Access) |
| Testing Report | 1095 | Expected Status    200 |
| Testing Report | 1096 | Actual Status    200 OK |
| Testing Report | 1097 | Request ID    98b39916-9e55-4275-bb23-61174b7c8a5b |
| Testing Report | 1098 | Test Case ID     7c8a5b |
| Testing Report | 1099 | Test Results    3/3 Passed |
| Testing Report | 1100 | Verdict    PASS |
| Testing Report | 1103 | Request    108 - Get Transaction by ID (Admin Account) |
| Testing Report | 1104 | Expected Status    200 |
| Testing Report | 1105 | Actual Status    200 OK |
| Testing Report | 1106 | Request ID    a1214493-ac0b-4b11-b3a5-36a3f7519591 |
| Testing Report | 1107 | Test Case ID     519591 |
| Testing Report | 1108 | Test Results    3/3 Passed |
| Testing Report | 1109 | Ledger Entries    4 |
| Testing Report | 1110 | Verdict    PASS |
| Testing Report | 1113 | Request     - Get Transaction Timeline (Valid Customer Access) |
| Testing Report | 1114 | Expected Status    200 |
| Testing Report | 1115 | Actual Status    200 OK |
| Testing Report | 1116 | Timeline Event    completed |
| Testing Report | 1117 | Actor Role    agent |
| Testing Report | 1118 | Test Results    3/3 Passed |
| Testing Report | 1119 | Verdict    PASS |
| Testing Report | 1121 | Request     - Get Transaction Timeline (Valid Agent Access) |
| Testing Report | 1122 | Expected Status    200 |
| Testing Report | 1123 | Actual Status    200 OK |
| Testing Report | 1124 | Timeline Event    completed |
| Testing Report | 1125 | Actor Role    agent |
| Testing Report | 1126 | Test Results    3/3 Passed |
| Testing Report | 1127 | Verdict    PASS |
| Testing Report | 1130 | Request    - Get Transaction Timeline (Admin Account) |
| Testing Report | 1131 | Expected Status    200 |
| Testing Report | 1132 | Actual Status    200 OK |
| Testing Report | 1133 | Timeline Event    completed |
| Testing Report | 1134 | Actor Role    agent |
| Testing Report | 1135 | Test Results    Passed |
| Testing Report | 1136 | Verdict    PASS |
| Testing Report | 1139 | Request     - Get Transaction Timeline (Missing Token) |
| Testing Report | 1140 | Expected Status    401 |
| Testing Report | 1141 | Actual Status    401 Unauthorized |
| Testing Report | 1142 | Error    Missing token |
| Testing Report | 1143 | Request ID    cccf8e2b-d806-4c54-8e9f-ccc8071f854f |
| Testing Report | 1144 | Test Case ID     71f854 |
| Testing Report | 1145 | Test Results    2/2 Passed |
| Testing Report | 1146 | Verdict    PASS |
| Testing Report | 1149 | Request     Get Transaction Timeline (Invalid Token) |
| Testing Report | 1150 | Expected Status    401 |
| Testing Report | 1151 | Actual Status    401 Unauthorized |
| Testing Report | 1152 | Expected Error    Invalid token |
| Testing Report | 1153 | Actual Error    Invalid token |
| Testing Report | 1154 | Request ID    5e5f5696-edaf-4a4b-936d-c2b4f0a8147e |
| Testing Report | 1155 | Test Case ID     a8147e |
| Testing Report | 1156 | Test Results    2/2 Passed |
| Testing Report | 1157 | Verdict    PASS |
| Testing Report | 1159 | Request     - Customer Merchant Payment (Valid Data) |
| Testing Report | 1160 | Expected Status    201 |
| Testing Report | 1161 | Actual Status    201 Created |
| Testing Report | 1162 | Request ID    04885673-5678-4eb9-80c9-53036d7cde4e |
| Testing Report | 1163 | Test Case ID     7cde4e |
| Testing Report | 1164 | Verdict    PASS |
| Testing Report | 1167 | Request    117 - Refund Merchant Payment (Partial Refund) |
| Testing Report | 1168 | HTTP Status    201 Created |
| Testing Report | 1169 | Transaction Type    refund |
| Testing Report | 1170 | Transaction Status    completed |
| Testing Report | 1171 | Refund Amount    ৳250 |
| Testing Report | 1172 | Fee Returned    250 poisha (৳2.50) |
| Testing Report | 1173 | Parent Transaction ID    d3737b87-70f2-41af-843f-68f1f6b22bf5 |
| Testing Report | 1174 | Request ID    68e6182a-be29-452c-8ba5-f960c7c41ed9 |
| Testing Report | 1175 | Test Case ID     c41ed9 |
| Testing Report | 1176 | Verdict    PASS |
| Testing Report | 1179 | Request    118 - Verify Original Transaction After Refund |
| Testing Report | 1180 | Expected Status    200 |
| Testing Report | 1181 | Actual Status    200 OK |
| Testing Report | 1182 | Original Transaction    d3737b87-70f2-41af-843f-68f1f6b22bf5 |
| Testing Report | 1183 | Original Amount    50000 poisha |
| Testing Report | 1184 | Refunded Amount    25000 poisha |
| Testing Report | 1185 | Remaining Refundable Amount    25000 poisha |
| Testing Report | 1186 | Request ID    0657c9c7-ee9a-45c5-91e9-cf47b0b2b8bd |
| Testing Report | 1187 | Test Case ID     b2b8bd |
| Testing Report | 1190 | Request    119 - Refund Merchant Payment (Remaining Amount) |
| Testing Report | 1191 | Transaction ID    b30e5b29-515a-4797-a691-61ca59c19408 |
| Testing Report | 1192 | Type    refund |
| Testing Report | 1193 | Status    completed |
| Testing Report | 1194 | Refund Amount    25000 poisha (৳250) |
| Testing Report | 1195 | Fee Returned    250 poisha (৳2.50) |
| Testing Report | 1196 | Parent Transaction ID    d3737b87-70f2-41af-843f-68f1f6b22bf5 |
| Testing Report | 1197 | Request ID    bc25f212-0edb-4f06-bd9b-353f98b835a5 |
| Testing Report | 1198 | Test Case ID    b835a5 |
| Testing Report | 1201 | Request    120 - Verify Original Transaction After Full Refund |
| Testing Report | 1202 | HTTP Status    200 OK |
| Testing Report | 1203 | Original Amount    50000 poisha (৳500) |
| Testing Report | 1204 | First Refund    25000 poisha |
| Testing Report | 1205 | Second Refund    25000 poisha |
| Testing Report | 1206 | Total Refunded    50000 poisha (৳500) |
| Testing Report | 1207 | Timeline Refund Events    2 |
| Testing Report | 1208 | Request ID    254b3c1c-81a6-479d-a9c2-648c72419021 |
| Testing Report | 1209 | Test Case ID     419021 |
| Testing Report | 1212 | Request  Refund Merchant Payment (Exceeding Refund Limit) |
| Testing Report | 1213 | Expected Status    400 Bad Request |
| Testing Report | 1214 | Actual Status    400 Bad Request |
| Testing Report | 1215 | Error Message    Refund amount exceeds the refundable balance |
| Testing Report | 1216 | Verdict    PASS |
| Testing Report | 1217 | Test Case ID    823061 |
| Testing Report | 1220 | Customer Cash-out (Valid Data) |
| Testing Report | 1221 | HTTP Status    201 Created |
| Testing Report | 1222 | Transaction Type    cash_out |
| Testing Report | 1223 | Transaction Status    completed |
| Testing Report | 1224 | Amount    10,000 poisha = ৳100 |
| Testing Report | 1225 | Customer Fee    1,000 poisha = ৳10 |
| Testing Report | 1226 | Agent Commission    700 poisha = ৳7 |
| Testing Report | 1227 | Customer  Debit    11,000 poisha = ৳110 |
| Testing Report | 1228 | Agent  Credit    10,700 poisha = ৳107 |
| Testing Report | 1229 | Verdict    PASS |
| Testing Report | 1230 | Test Case ID: 909681 |
| Testing Report | 1233 | Cash-out (Missing Token) |
| Testing Report | 1234 | Expected Status    401 |
| Testing Report | 1235 | Actual Status    401 |
| Testing Report | 1236 | Error Message    Missing token |
| Testing Report | 1237 | Script Tests    2/2 Passed |
| Testing Report | 1238 | Verdict    PASS |
| Testing Report | 1239 | id a53502 |
| Testing Report | 1243 | Request    124 - Cash-out (Wrong Role - Agent) |
| Testing Report | 1244 | Expected Status    403 |
| Testing Report | 1245 | Actual Status    403 |
| Testing Report | 1246 | Error    Only customer accounts can cash out |
| Testing Report | 1247 | Script Tests    2/2 Passed |
| Testing Report | 1248 | Verdict    PASS |
| Testing Report | 1249 | Test Case ID    382663 |
| Testing Report | 1252 | Request    125 - Cash-out (Missing Agent Phone) |
| Testing Report | 1253 | Expected Status    400 |
| Testing Report | 1254 | Actual Status    400 |
| Testing Report | 1255 | Error    agentPhone, amount and pin are required |
| Testing Report | 1256 | Script Tests    2/2 Passed |
| Testing Report | 1257 | Verdict    PASS |
| Testing Report | 1260 | Cash-out (Missing Amount)- |
| Testing Report | 1261 | Expected Status    400 |
| Testing Report | 1262 | Actual Status    400 |
| Testing Report | 1263 | Error    agentPhone, amount and pin are required |
| Testing Report | 1264 | Verdict    PASS |
| Testing Report | 1265 | Test Case ID    6091d7 |
| Testing Report | 1268 | Cash-out (Missing PIN) |
| Testing Report | 1269 | Expected Status    400 |
| Testing Report | 1270 | Actual Status    400 |
| Testing Report | 1271 | Error    agentPhone, amount and pin are required |
| Testing Report | 1272 | Test Case ID    d3462 |
| Testing Report | 1273 | Verdict    PASS |
| Testing Report | 1274 | Request ID: 8d3462 |
| Testing Report | 1278 | Cash-out (Non-integer Amount) |
| Testing Report | 1279 | Amount    10000.5 |
| Testing Report | 1280 | Expected Status    400 |
| Testing Report | 1281 | Actual Status    400 |
| Testing Report | 1282 | Error    amount must be a positive integer (poisha) |
| Testing Report | 1283 | Test Case ID    3f4241 |
| Testing Report | 1284 | Verdict    PASS |
| Testing Report | 1287 | Expected Status    404 |
| Testing Report | 1288 | Actual Status    404 |
| Testing Report | 1289 | Error    Agent not found |
| Testing Report | 1290 | Verdict    PASS |
| Testing Report | 1291 | Test Case ID    755a96 |
| Testing Report | 1294 | Cash-out (Target is Not an Agent) |
| Testing Report | 1295 | Expected Status    400 |
| Testing Report | 1296 | Actual Status    400 |
| Testing Report | 1297 | Error    Cash-out target must be an agent account |
| Testing Report | 1298 | Test Case ID    f8a78c |
| Testing Report | 1301 | Cash-out (Invalid PIN) |
| Testing Report | 1302 | Expected Status    401 |
| Testing Report | 1303 | Actual Status    401 |
| Testing Report | 1304 | Error    Incorrect PIN |
| Testing Report | 1305 | Test Case ID 77dddb |
| Testing Report | 1306 | Verdict    PASS |
| Testing Report | 1309 | Cash-out (Below Minimum Amount) |
| Testing Report | 1310 | Amount    999 poisha |
| Testing Report | 1311 | Expected Status    400 |
| Testing Report | 1312 | Actual Status    400 |
| Testing Report | 1313 | Error    amount must be at least 1000 |
| Testing Report | 1314 | Test Case ID    b48c10 |
| Testing Report | 1315 | Script Tests    2/2 Passed |
| Testing Report | 1316 | Verdict    PASS |
| Testing Report | 1319 | Cash-out (Insufficient Balance) |
| Testing Report | 1320 | Expected Status    400 |
| Testing Report | 1321 | Actual Status    400 |
| Testing Report | 1322 | Error    Insufficient balance |
| Testing Report | 1323 | Test Case ID    e983fb |
| Testing Report | 1324 | Verdict    PASS |
| Testing Report | 1327 | Verify Customer Wallet Balance |
| Testing Report | 1328 | HTTP Status    200 |
| Testing Report | 1329 | Customer Balance    88,500 poisha = ৳885 |
| Testing Report | 1330 | Daily Used    10,000 poisha |
| Testing Report | 1331 | Monthly Used    60,000 poisha |
| Testing Report | 1332 | Tier    BASIC |
| Testing Report | 1333 | KYC Status    unverified |
| Testing Report | 1334 | Test Case ID    d8a5eb |
| Testing Report | 1337 | Verify Cash-out Transaction Details |
| Testing Report | 1338 | - Transaction ID:74cef9 |
| Testing Report | 1339 | - Type: cash_out |
| Testing Report | 1340 | - Status: completed |
| Testing Report | 1341 | - Amount: 10,000 poisha (100) |
| Testing Report | 1342 | - Fee: 1,000 poisha (10) |
| Testing Report | 1343 | - Agent Commission: 700 poisha (7) |
| Testing Report | 1347 | Verify Agent Wallet After Duplicate Cash-out |
| Testing Report | 1348 | - HTTP Status: 200 OK |
| Testing Report | 1349 | - Agent Balance: 421,900 poisha  |
| Testing Report | 1350 | - Test Case ID: 2629f5 |
| Testing Report | 1354 | Create Payment Request |
| Testing Report | 1355 | Request ID    58b9f2 |
| Testing Report | 1356 | Requester    Mina Rahman |
| Testing Report | 1357 | Payer    Bob Rahman |
| Testing Report | 1358 | Amount    5,000 poisha (৳50) |
| Testing Report | 1359 | Status    pending |
| Testing Report | 1360 | Note    null |
| Testing Report | 1361 | Transaction ID    null |
| Testing Report | 1364 | Verify Payment Request Details |
| Testing Report | 1365 | Requester    Mina |
| Testing Report | 1366 | Payer    Bob |
| Testing Report | 1367 | Amount    5,000 poisha (50) |
| Testing Report | 1368 | Status    pending |
| Testing Report | 1369 | Transaction ID    null |
| Testing Report | 1370 | Test Case ID    be82f7 |
| Testing Report | 1373 | Get Payment Requests List |
| Testing Report | 1374 | - Payment Request ID: a6c399 |
| Testing Report | 1375 | - Amount: 5,000 poisha (৳50) |
| Testing Report | 1376 | - Status: 200 0k |
| Testing Report | 1377 | - Requester: Mina |
| Testing Report | 1378 | - Payer: Bob |
| Testing Report | 1381 | Test Case ID: d410c7 |
| Testing Report | 1382 | Test Title: Get Payment Requests Without Token |
| Testing Report | 1383 | Expected Status: 401 |
| Testing Report | 1384 | Actual Status: 401 |
| Testing Report | 1385 | Actual Result: Missing token |
| Testing Report | 1386 | Verdict: PASS |
| Testing Report | 1389 | Test Case ID: 90c906 |
| Testing Report | 1390 | Test Title: Get Payment Request Details Without Token |
| Testing Report | 1391 | Expected Status: 401 |
| Testing Report | 1392 | Actual Status: 401 |
| Testing Report | 1393 | Actual Result: Missing token |
| Testing Report | 1394 | Verdict: PASS |
| Testing Report | 1397 | Non-Existing Payment Request |
| Testing Report | 1398 | - Error: Payment request not found |
| Testing Report | 1399 | - Test Case ID: fd7ea4 |
| Testing Report | 1401 | Test Case ID: 3d4e56 |
| Testing Report | 1402 | Test Title: Verify Payment Request Details |
| Testing Report | 1403 | Expected Status: 200 |
| Testing Report | 1404 | Actual Status: 200 |
| Testing Report | 1405 | Actual Result: Payment request details returned successfully. |
| Testing Report | 1406 | Verdict: PASS |
| Testing Report | 1409 | Get Payment Requests with Invalid Sort |
| Testing Report | 1410 | Test Case ID: efe1d8 |
| Testing Report | 1411 | Test Title: Get Payment Requests with Invalid Sort |
| Testing Report | 1412 | Expected Status: 400 |
| Testing Report | 1413 | Actual Status: 400 |
| Testing Report | 1414 | Actual Result: sort_by must be asc or desc |
| Testing Report | 1415 | Verdict: PASS |
| Testing Report | 1418 | ### Test Case: Get Payment Requests Filtered by Invalid Status |
| Testing Report | 1420 | - Pre-condition: Customer is authenticated. |
| Testing Report | 1421 | - Steps: Send GET request with filter_field=status and filter_value=invalid. |
| Testing Report | 1422 | - Expected Status Code: Not specified in API documentation. |
| Testing Report | 1423 | - Actual Status Code: 200 |
| Testing Report | 1424 | - Actual Result: Empty array returned. |
| Testing Report | 1425 | - Verdict: Observation (requires specification review). |
| Testing Report | 1428 | ### Test Case: Get Payment Requests Filtered by Amount |
| Testing Report | 1430 | - Test Case ID: a6c399 |
| Testing Report | 1431 | - Pre-condition: Customer is authenticated. |
| Testing Report | 1432 | - Steps: Send GET request with filter_field=amount and filter_value=5000. |
| Testing Report | 1433 | - Expected Status Code: 200 |
| Testing Report | 1434 | - Actual Status Code: 200 |
| Testing Report | 1435 | - Actual Result: Payment request with amount 5000 was returned. Its current status was expired. |
| Testing Report | 1436 | - Verdict: PASS |
| Testing Report | 1439 | ### Test Case: Get Payment Requests Filtered by Requester ID |
| Testing Report | 1441 | - Test Case ID: a6c399 |
| Testing Report | 1442 | - Pre-condition: Customer Mina is authenticated. |
| Testing Report | 1443 | - Steps: Send GET request with filter_field=requesterId and Mina's requester ID. |
| Testing Report | 1444 | - Expected Status Code: 200 |
| Testing Report | 1445 | - Actual Status Code: 200 |
| Testing Report | 1446 | - Actual Result: Payment request belonging to the specified requester was returned. |
| Testing Report | 1447 | - Verdict: PASS |
| Testing Report | 1449 | ### Test Case: Get Payment Requests Filtered by Payer ID |
| Testing Report | 1451 | - Test Case ID: a6c399 |
| Testing Report | 1452 | - Pre-condition: Customer Mina is authenticated. |
| Testing Report | 1453 | - Steps: Send GET request with filter_field=payerId and Bob's payer ID. |
| Testing Report | 1454 | - Expected Status Code: 200 |
| Testing Report | 1455 | - Actual Status Code: 200 |
| Testing Report | 1456 | - Actual Result: Payment request associated with the specified payer was returned. |
| Testing Report | 1457 | - Verdict: PASS |
| Testing Report | 1460 | ### Test Case: Create New Payment Request |
| Testing Report | 1462 | - Test Case ID: e5fb6c |
| Testing Report | 1463 | - Pre-condition: Mina is authenticated as a customer; Bob is a registered customer. |
| Testing Report | 1464 | - Steps: Send POST request to `/payment-requests` with payerPhone, amount, expiresInMinutes, and note. |
| Testing Report | 1465 | - Expected Status Code: 201 |
| Testing Report | 1466 | - Actual Status Code: 201 |
| Testing Report | 1467 | - Actual Result: Payment request created successfully with pending status. |
| Testing Report | 1468 | - Verdict: PASS |
| Testing Report | 1471 | ### Test Case: Verify New Payment Request Details |
| Testing Report | 1473 | - Test Case ID: 21fba2 |
| Testing Report | 1474 | - Pre-condition: Mina is authenticated and the payment request exists. |
| Testing Report | 1475 | - Steps: Send GET request to `/payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f`. |
| Testing Report | 1476 | - Expected Status Code: 200 |
| Testing Report | 1477 | - Actual Status Code: 200 |
| Testing Report | 1478 | - Actual Result: Payment request details returned successfully with pending status and amount 5000. |
| Testing Report | 1479 | - Verdict: PASS |
| Testing Report | 1482 | Test Case    Missing Amount |
| Testing Report | 1483 | Request ID    f4e9caad-d0f4-4b22-ac25-993dd5a3c42a |
| Testing Report | 1484 | Test ID    5a3c42 |
| Testing Report | 1485 | Expected Status    400 Bad Request |
| Testing Report | 1486 | Actual Response    payerPhone and amount are required |
| Testing Report | 1489 | Field    Result |
| Testing Report | 1490 | Test ID    588af2 |
| Testing Report | 1491 | Request ID    46d1c612-3070-475c-9519-cac66d588af2 |
| Testing Report | 1492 | Test Name    Create Payment Request Below Minimum Amount |
| Testing Report | 1493 | Input    amount = 999 poisha |
| Testing Report | 1494 | Expected Status    400 Bad Request |
| Testing Report | 1495 | Actual Status    400 Bad Request |
| Testing Report | 1496 | Response    amount must be at least 1000 |
| Testing Report | 1497 | Verdict    PASS |
| Testing Report | 1500 | Invalid Expiry Time |
| Testing Report | 1501 | Test ID    3aa50a |
| Testing Report | 1502 | Input    expiresInMinutes = 4 |
| Testing Report | 1503 | Expected Status    400 Bad Request |
| Testing Report | 1504 | Actual Status    400 Bad Request |
| Testing Report | 1505 | Response    expiresInMinutes must be an integer between 5 and 1440 |
| Testing Report | 1506 | Verdict    PASS |
| Testing Report | 1508 | Long Note Validation |
| Testing Report | 1509 | Test ID    bac536 |
| Testing Report | 1510 | Input    Note length over 100 characters |
| Testing Report | 1511 | Expected Status    400 Bad Request |
| Testing Report | 1512 | Actual Status    400 Bad Request |
| Testing Report | 1513 | Response    note must be at most 100 characters |
| Testing Report | 1514 | Verdict    PASS |
| Testing Report | 1517 | Payment Request with Excessive Expiry |
| Testing Report | 1518 | Field    Result |
| Testing Report | 1519 | Test ID    9050ea |
| Testing Report | 1520 | Input    expiresInMinutes = 1441 |
| Testing Report | 1521 | Expected Status    400 Bad Request |
| Testing Report | 1522 | Actual Status    400 Bad Request |
| Testing Report | 1523 | Response    expiresInMinutes must be an integer between 5 and 1440 |
| Testing Report | 1524 | Verdict    PASS |
| Testing Report | 1526 | Field    Result |
| Testing Report | 1527 | Request Name    Send Money - Valid Transaction |
| Testing Report | 1528 | Test ID    56fb11 |
| Testing Report | 1529 | Sender    Mina |
| Testing Report | 1530 | Recipient    Bob |
| Testing Report | 1531 | Amount    1000 poisha |
| Testing Report | 1532 | Actual Fee    500 poisha |
| Testing Report | 1533 | Expected Status    201 Created |
| Testing Report | 1534 | Actual Status    201 Created |
| Testing Report | 1536 | Field    Result |
| Testing Report | 1537 | Test ID    01e354 |
| Testing Report | 1538 | Input    recipientPhone missing |
| Testing Report | 1539 | Expected Status    400 Bad Request |
| Testing Report | 1540 | Actual Status    400 Bad Request |
| Testing Report | 1541 | Response    recipientPhone, amount and pin are required |
| Testing Report | 1542 | Verdict    PASS |
| Testing Report | 1546 | Test Name    Send Money Below Minimum Amount |
| Testing Report | 1547 | Test ID    a81041 |
| Testing Report | 1548 | Input    amount = 999 poisha |
| Testing Report | 1549 | Expected Status    400 Bad Request |
| Testing Report | 1550 | Actual Status    400 Bad Request |
| Testing Report | 1551 | Response    amount must be at least 1000 |
| Testing Report | 1552 | Verdict    PASS |
| Testing Report | 1554 | Test Name    Send Money to Own Account |
| Testing Report | 1555 | Test ID    73a116 |
| Testing Report | 1556 | Input     phone number |
| Testing Report | 1557 | Expected Status    400 Bad Request |
| Testing Report | 1558 | Actual Status    400 Bad Request |
| Testing Report | 1559 | Response    Cannot send money to yourself |
| Testing Report | 1560 | Verdict    PASS |
| Testing Report | 1563 | Test Name    Send Money to Agent Account |
| Testing Report | 1564 | Test ID    de91aa |
| Testing Report | 1565 | Request ID    f43a0cfa-bc7f-4f45-856d-7a6395de91aa |
| Testing Report | 1566 | Recipient    Agent Imran |
| Testing Report | 1567 | Expected Status    400 Bad Request |
| Testing Report | 1568 | Actual Status    400 Bad Request |
| Testing Report | 1569 | Response    Recipient must be a customer account |
| Testing Report | 1570 | Verdict    PASS |
| Testing Report | 1573 | Test Name    Send Money with Long Reference |
| Testing Report | 1574 | Test ID    182b44 |
| Testing Report | 1575 | Input    Reference over 100 characters |
| Testing Report | 1576 | Expected Status    400 Bad Request |
| Testing Report | 1577 | Actual Status    400 Bad Request |
| Testing Report | 1578 | Response    reference must be at most 100 characters |
| Testing Report | 1579 | Verdict    PASS |
| Testing Report | 1582 | ### TC-SM-011: Send Money with Invalid Authentication Token |
| Testing Report | 1583 | - Expected Status Code: 401 |
| Testing Report | 1584 | - Actual Status Code: 401 |
| Testing Report | 1585 | - Verdict: PASS |
| Testing Report | 1589 | Verify Send Money Transaction Details |
| Testing Report | 1590 | - Type: send |
| Testing Report | 1591 | - Status: completed |
| Testing Report | 1592 | - Amount: 1000 poisha (10) |
| Testing Report | 1593 | - Fee: 500 poisha (5) |
| Testing Report | 1594 | - Total Debit: 1500 poisha (15) |
| Testing Report | 1595 | - Test ID: 2d6a38 |
| Testing Report | 1598 | Send Money Exceeding Transaction Limit |
| Testing Report | 1599 | - Expected Status: 400 Bad Request |
| Testing Report | 1600 | - Actual Status: 400 Bad Request |
| Testing Report | 1601 | - Response: Per-transaction limit exceeded |
| Testing Report | 1602 | - Test ID: 3d14ff |
| Testing Report | 1604 | Submit KYC Application |
| Testing Report | 1605 | - Actual Status: 201 Created |
| Testing Report | 1606 |  KYC Status: 200 0k |
| Testing Report | 1607 | - Test ID: 8c5a81 |
| Testing Report | 1609 | TC-KYC-002 Verify KYC Submission Status |
| Testing Report | 1610 | - Expected Status: 200 OK |
| Testing Report | 1611 | - Actual Status: 200 OK |
| Testing Report | 1612 | - KYC Status: submitted |
| Testing Report | 1613 | - Test ID: 3e4e2d |
| Testing Report | 1616 | TC-KYC-003  Submit KYC Without Authentication |
| Testing Report | 1617 | - Expected Status: 401 Unauthorized |
| Testing Report | 1618 | - Actual Status: 401 Unauthorized |
| Testing Report | 1619 | - Response: Missing token |
| Testing Report | 1620 | - Test ID: b35755  |
| Testing Report | 1622 | TC-KYC-004 – Submit KYC with Invalid NID |
| Testing Report | 1623 | - Expected Status: 400 Bad Request |
| Testing Report | 1624 | - Actual Status: 400 Bad Request |
| Testing Report | 1625 | - Response: nidNumber must be 10, 13 or 17 digits |
| Testing Report | 1626 | - Test ID: b85e98 |
| Testing Report | 1628 | C-KYC-005 – Submit KYC with Invalid Date of Birth |
| Testing Report | 1629 | - Expected Status: 400 Bad Request |
| Testing Report | 1630 | - Actual Status: 400 Bad Request |
| Testing Report | 1631 | - Response: dateOfBirth must be a valid date in YYYY-MM-DD format |
| Testing Report | 1632 | - Test ID: d7d680 |
| Testing Report | 1635 | TC-KYC-006 – Admin Get All KYC Submissions |
| Testing Report | 1636 | - Expected Status: 200 OK |
| Testing Report | 1637 | - Actual Status: 200 OK |
| Testing Report | 1638 | - KYC Status: submitted |
| Testing Report | 1639 | - KYC Submission ID: e0951f |
| Testing Report | 1640 | - Verdict: PASS |
| Testing Report | 1644 | TC-KYC-007 – Admin Approve KYC |
| Testing Report | 1645 | - Expected Status: 200 OK |
| Testing Report | 1646 | - Actual Status: 200 OK |
| Testing Report | 1647 | - KYC Status: verified |
| Testing Report | 1648 | - Reviewed At: 2026-12-14T14:52:25.432Z |
| Testing Report | 1649 | - Test ID: e5b58b |
| Testing Report | 1652 | TC-KYC-008 – Verify Customer KYC After Approval |
| Testing Report | 1653 | - Expected Status: 200 OK |
| Testing Report | 1654 | - Actual Status: 200 OK |
| Testing Report | 1655 | - KYC Status: verified |
| Testing Report | 1656 | - Account Tier: FULL |
| Testing Report | 1657 | - Test ID: 0e0854 |
| Testing Report | 1660 | TC-DIS-002 – Create Dispute for Fully Refunded Payment |
| Testing Report | 1661 | - Expected Status: 409 Conflict |
| Testing Report | 1662 | - Actual Status: 409 Conflict |
| Testing Report | 1663 | - Response: Transaction has already been fully refunded |
| Testing Report | 1664 | - Test ID: c098d6 |
| Testing Report | 1667 | TC-KYC-011 – Admin Reject Bob KYC |
| Testing Report | 1668 | - Expected Status: 200 OK |
| Testing Report | 1669 | - Actual Status: 200 OK |
| Testing Report | 1670 | - Customer: Bob Rahman |
| Testing Report | 1671 | - KYC Status: rejected |
| Testing Report | 1672 | - Rejection Reason: NID photo unreadable |
| Testing Report | 1673 | - Test ID: 44972e |
| Testing Report | 1676 | TC-KYC-012 – Verify Bob Rejected KYC |
| Testing Report | 1677 | - Expected Status: 200 OK |
| Testing Report | 1678 | - Actual Status: 200 OK |
| Testing Report | 1679 | - Customer: Bob Rahman |
| Testing Report | 1680 | - KYC Status: rejected |
| Testing Report | 1681 | - Tier: BASIC |
| Testing Report | 1682 | - Test ID: c46100 |
| Testing Report | 1685 | Merchant Payment Successful |
| Testing Report | 1686 | Field    Actual Result |
| Testing Report | 1687 | Status    201 Created |
| Testing Report | 1688 | Transaction Type    merchant_payment |
| Testing Report | 1689 | Transaction ID    4d844430-7158-43f1-88ab-2d6286bffc3e |
| Testing Report | 1690 | Amount    5,000 poisha (৳50) |
| Testing Report | 1691 | Merchant Fee    50 poisha |
| Testing Report | 1692 | Refunded Amount    0 |
| Testing Report | 1693 | Test ID    4d2128 |
| Testing Report | 1696 | Transaction ID    4d844430-7158-43f1-88ab-2d6286bffc3e |
| Testing Report | 1697 | Reason    not_received |
| Testing Report | 1698 | Status    opened |
| Testing Report | 1699 | Refunded Amount    0 |
| Testing Report | 1700 | Test ID: f36205 |
| Testing Report | 1704 | - Dispute ID: aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd |
| Testing Report | 1705 | - Transaction ID: 4d844430-7158-43f1-88ab-2d6286bffc3e |
| Testing Report | 1706 | - Reason: not_received |
| Testing Report | 1707 | - Status: opened |
| Testing Report | 1708 | - Refunded Amount: 0 |
| Testing Report | 1712 | Admin Review Dispute |
| Testing Report | 1713 | Dispute ID    aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd |
| Testing Report | 1714 | Previous Status    opened |
| Testing Report | 1715 | Current Status    under_review |
| Testing Report | 1716 | Refunded Amount    0 |
| Testing Report | 1717 | Request ID    127a3e |
| Testing Report | 1721 | Dispute ID    aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd |
| Testing Report | 1722 | Status    refunded |
| Testing Report | 1723 | Refunded Amount    2000 poisha (৳20) |
| Testing Report | 1724 | Resolution Note    Partial refund approved |
| Testing Report | 1725 | Refund Transaction ID    3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| Testing Report | 1726 | Request ID    c7835af9-565a-48b3-8a13-03dee1514d07 |
| Testing Report | 1730 | Field    Actual Result |
| Testing Report | 1731 | Dispute ID    aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd |
| Testing Report | 1732 | Status    refunded |
| Testing Report | 1733 | Refunded Amount    2000 poisha (৳20) |
| Testing Report | 1734 | Resolution Note    Partial refund approved |
| Testing Report | 1735 | Request ID    931fa823-33ab-461c-9d56-1c60816e8336 |
| Testing Report | 1736 | Test ID    168336 |
| Testing Report | 1739 | Field    Actual Result |
| Testing Report | 1740 | Transaction ID    3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| Testing Report | 1741 | Type    refund |
| Testing Report | 1742 | Status    completed |
| Testing Report | 1743 | From    Merchant Sabbir |
| Testing Report | 1744 | To    Customer Mina |
| Testing Report | 1745 | Refund Amount    2000 poisha (৳20) |
| Testing Report | 1746 | Fee    0 |
| Testing Report | 1747 | Parent Transaction ID    4d844430-7158-43f1-88ab-2d6286bffc3e |
| Testing Report | 1748 | Request ID    ecf9c2 |
| Testing Report | 1751 | Test Case ID: 1fcdcf |
| Testing Report | 1752 | Test Case Title: Verify Wallet Balance After Partial Refund |
| Testing Report | 1753 | - Module: Wallet |
| Testing Report | 1754 | - Method: GET |
| Testing Report | 1755 | - Endpoint: /wallet |
| Testing Report | 1756 | - Step |
| Testing Report | 1757 |   1. Customer token  |
| Testing Report | 1758 |   2. GET /wallet request |
| Testing Report | 1759 | - Actual Result: API 200 OK |
| Testing Report | 1760 | - Verdict: PASS |
| Testing Report | 1763 | test ID    64b2b6 |
| Testing Report | 1764 | Endpoint    GET /disputes/:id |
| Testing Report | 1765 | User    Bob |
| Testing Report | 1766 | Dispute Owner    Mina |
| Testing Report | 1767 | Expected Status    403 |
| Testing Report | 1768 | Actual Status    403 |
| Testing Report | 1769 | Verdict    PASS |
| Testing Report | 1772 | Test ID    c802a1 |
| Testing Report | 1773 | Endpoint    POST /kyc |
| Testing Report | 1774 | Role    Merchant |
| Testing Report | 1775 | Expected Status    403 |
| Testing Report | 1776 | Actual Status    403 |
| Testing Report | 1777 | Verdict    PASS |
| Testing Report | 1778 | Response: |
| Testing Report | 1779 | Only customer accounts can submit KYC |
| Testing Report | 1782 | Test ID    189db3 |
| Testing Report | 1783 | Endpoint    POST /kyc |
| Testing Report | 1784 | Missing Field    dateOfBirth |
| Testing Report | 1785 | Expected Status    400 |
| Testing Report | 1786 | Actual Status    400 |
| Testing Report | 1787 | Verdict    PASS |
| Testing Report | 1788 | Response: |
| Testing Report | 1789 | fullName, nidNumber and dateOfBirth are required |
| Testing Report | 1792 | KYC Under-18 Validation |
| Testing Report | 1793 | Test ID    4866ca |
| Testing Report | 1794 | Endpoint    POST /kyc |
| Testing Report | 1795 | Date of Birth    2015-05-20 |
| Testing Report | 1796 | Expected Status    400 |
| Testing Report | 1797 | Actual Status    400 |
| Testing Report | 1798 | Verdict    PASS |
| Testing Report | 1799 | Response: You must be at least 18 years old |
| Testing Report | 1803 | Duplicate NID Validation |
| Testing Report | 1804 | Test ID    34b677 |
| Testing Report | 1805 | Endpoint    POST /kyc |
| Testing Report | 1806 | Expected Status    409 |
| Testing Report | 1807 | Actual Status    409 |
| Testing Report | 1808 | Verdict    PASS |
| Testing Report | 1812 | Test ID    54f9ec |
| Testing Report | 1813 | Endpoint    POST /kyc |
| Testing Report | 1814 | Expected Status    409 |
| Testing Report | 1815 | Actual Status    409 |
| Testing Report | 1816 | Verdict    PASS |
| Testing Report | 1817 | Response: KYC is already verified |
| Testing Report | 1820 | Test ID    34509f |
| Testing Report | 1821 | Endpoint    POST /kyc |
| Testing Report | 1822 | Expected Status    400 |
| Testing Report | 1823 | Actual Status    400 |
| Testing Report | 1824 | Verdict    PASS |
| Testing Report | 1825 | Response: |
| Testing Report | 1826 | You must be at least 18 years old |
| Testing Report | 1829 | Change PIN With Invalid New PIN |
| Testing Report | 1830 | Field    Result |
| Testing Report | 1831 | Test ID    5723cd |
| Testing Report | 1832 | Endpoint    POST /me/pin |
| Testing Report | 1833 | Expected Status    400 |
| Testing Report | 1834 | Actual Status    400 |
| Testing Report | 1835 | Verdict    PASS |
| Testing Report | 1836 | Response: PIN must be exactly 5 digits |
| Testing Report | 1838 | Change PIN With Missing Fields |
| Testing Report | 1839 | Test ID    1f5f20 |
| Testing Report | 1840 | Endpoint    POST /me/pin |
| Testing Report | 1841 | Expected Status    400 |
| Testing Report | 1842 | Actual Status    400 |
| Testing Report | 1843 | Verdict    PASS |
| Testing Report | 1846 | Change PIN Same as Current PIN |
| Testing Report | 1847 | Test ID    00705a |
| Testing Report | 1848 | Endpoint    POST /me/pin |
| Testing Report | 1849 | Expected Status    400 |
| Testing Report | 1850 | Actual Status    400 |
| Testing Report | 1851 | Verdict    PASS |
| Testing Report | 1852 | Response: New PIN must be different from the current PIN |
