# Wireshark HTTP Analysis

## Overview
This lab focused on analyzing HTTP behavior using Wireshark. The goal was to observe HTTP request and response traffic in practice, examine headers and status codes, study conditional GET behavior, review how larger responses are segmented across TCP, and analyze how browsers retrieve multiple objects and handle HTTP authentication.

## Objective
- Capture and inspect HTTP traffic in Wireshark
- Identify common HTTP request and response fields
- Analyze HTTP status codes and response behavior
- Examine conditional GET requests and `304 Not Modified` responses
- Observe how larger HTTP responses are carried over multiple TCP segments
- Study retrieval of embedded objects and HTTP authentication behavior

## Tools Used
- Wireshark
- Web browser
- HTTP test pages from the Wireshark lab environment

## Key Tasks Performed

### Basic HTTP Request and Response Analysis
- Captured a standard HTTP GET request and corresponding server response
- Identified HTTP version usage for both the browser and server
- Examined headers such as `User-Agent`, `Accept`, and `Accept-Encoding`
- Interpreted status code, last-modified time, and content-length values

### Conditional GET Analysis
- Compared an initial GET request with a follow-up request using `If-Modified-Since`
- Observed the server return `304 Not Modified` rather than retransmitting the object
- Used packet details to confirm that the object body was not returned in the second response

### Large Object and TCP Segmentation Analysis
- Analyzed an HTTP response carrying a larger HTML file
- Identified how a single HTTP response was delivered across multiple TCP segments
- Matched GET and response packet numbers for the Bill of Rights example

### Multi-Object Retrieval
- Reviewed how the browser sent additional GET requests for embedded page objects
- Identified the destination addresses for multiple GET requests
- Interpreted whether image retrieval occurred serially or in parallel

### HTTP Authentication Analysis
- Observed an initial `401 Unauthorized` response from the server
- Identified the `Authorization: Basic` header added in the browser’s second GET request
- Connected the authentication challenge/response behavior to actual captured traffic

## Key Findings
- Both browser and server used HTTP/1.1 in the basic exchange
- The initial HTTP request included useful browser capability headers such as accepted languages and encodings
- Conditional GET behavior reduced unnecessary data transfer through `304 Not Modified`
- A larger HTTP response required multiple TCP segments for delivery
- Browsers may send multiple GET requests for page objects hosted on the same or different endpoints
- HTTP basic authentication adds an authorization field after an initial unauthorized response

## Key Skills Demonstrated
- HTTP traffic analysis
- Packet inspection with Wireshark
- Protocol interpretation
- Header and status code analysis
- Understanding of conditional caching behavior
- Multi-object web traffic analysis
- Technical documentation

## Screenshots

### HTTP GET Request Headers
![HTTP GET Request Headers](screenshots/http-get-request.png)

### HTTP 200 OK Response
![HTTP 200 OK Response](screenshots/http-200-ok-response.png)

### Conditional GET and 304 Not Modified
![Conditional GET and 304 Not Modified](screenshots/http-304-not-modified.png)

### Large Object Response and TCP Segmentation
![Large Object Response and TCP Segmentation](screenshots/http-large-object-segmentation.png)

### Multi-Object Retrieval
![Multi-Object Retrieval](screenshots/http-multi-object-retrieval.png)

### HTTP Basic Authentication Flow
![HTTP Basic Authentication Flow](screenshots/http-basic-auth.png)

## What I Learned
This lab helped me understand how HTTP concepts from class appear in real traffic. Instead of only reading about headers, caching, segmentation, and authentication, I was able to inspect the actual packets involved and connect the protocol behavior to what the browser and server were doing in practice.
