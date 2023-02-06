# Overview
The goal of this assignment is to demonstrate how DNS uses both TCP and UDP. This can be shown with tools such as `nslookup` and WireShark.
# Useful Commands and Instructions
When analyzing a WireShark capture, you can view streams such as TCP and UDP streams by selecting the "Analyze" tab and hovering over "Follow" and then selecting your stream of choice.
# Issues and Troubleshooting
Initially I didn't see the TCP stream when viewing the last WireShark capture. It wasn't until I selected a TCP packet (and used this filter: `tcp.stream eq 0`) that I was able to select "TCP Stream".