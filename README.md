# Burp Suite SQL Injection Testing in DVWA

## Project Overview

This project demonstrates SQL Injection testing in a controlled DVWA (Damn Vulnerable Web Application) lab environment using Burp Suite.

## Objective

To identify and validate a SQL Injection vulnerability by intercepting and modifying HTTP requests.

## Tools Used

* Burp Suite
* DVWA
* Firefox Browser

## Testing Workflow

1. Configured DVWA Security Level to Low.
2. Intercepted HTTP requests using Burp Suite Proxy.
3. Captured the vulnerable request.
4. Sent the request to Repeater.
5. Modified the `id` parameter with a SQL Injection payload.
6. Analyzed server responses.
7. Confirmed the vulnerability by retrieving multiple records.

## Payload Used

```sql
1' OR '1'='1
```

## Results

The application returned multiple user records after modifying the input parameter, confirming the presence of a SQL Injection vulnerability.

## Screenshots

Add the following screenshots:

* Security Level Low
* SQL Injection Page
* Intercepted Request
* Request Sent to Repeater
* Modified Payload
* Burp Response
* Successful SQL Injection Result

## Disclaimer

This project was performed only in an authorized DVWA lab environment for educational and learning purposes.
