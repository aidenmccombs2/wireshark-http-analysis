# Findings Summary

## Main Observations
- The browser and server communicated using HTTP/1.1
- HTTP requests included capability and preference headers such as language, encoding, and browser details
- The server returned `200 OK` for successful object retrieval
- Conditional GET requests used `If-Modified-Since`
- The server responded with `304 Not Modified` when the object had not changed
- Larger HTTP responses were carried over multiple TCP segments
- Embedded objects generated additional GET requests
- HTTP authentication behavior included an initial `401 Unauthorized` followed by a second request with an `Authorization` header

## Why It Matters
- HTTP traffic analysis is foundational for understanding normal web behavior
- Packet-level visibility can help troubleshoot application, caching, and authentication issues
- Understanding headers and response patterns helps explain how browsers and servers interact
