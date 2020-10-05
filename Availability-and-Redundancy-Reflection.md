# Purpose
In this reflection I wanted to look back on the work that I have done in Projects 1-3 with an eye to security. Where have I left my network unsecure, and how could I address these issues?

# Problems
## Problem 1
There are no VRRP Passwords currently configured for any VRRP group

## Problem 2
Only web01 is currently protected by google authentication for ssh, making web02 an easy target.

## Problem 3
Web01 and Web02 both send database updates in the clear

# Solutions
## Solution 1
Enable passwords in all VRRP Configs
## Solution 2
Update web02's ssh config to have google authentication.
## Solution 3
Update WordPress configuration to use SSL to send database updates.