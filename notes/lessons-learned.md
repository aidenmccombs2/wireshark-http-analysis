# Lessons Learned

## Main Takeaways
- HTTP behavior is much easier to understand when viewed in real packet captures
- Request and response headers provide important context about client capabilities and server behavior
- Conditional GETs reduce unnecessary retransmission of unchanged objects
- Larger responses are often segmented across multiple TCP packets
- Authentication workflows are clearly visible in packet traces when examined carefully

## Reflection
This lab gave me more confidence reading HTTP traffic in Wireshark and connecting browser behavior to underlying network packets. It also helped me better understand caching, segmentation, object retrieval, and authentication from a practical troubleshooting perspective.