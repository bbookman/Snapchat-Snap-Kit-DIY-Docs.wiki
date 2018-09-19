# Steps to Reproduce
1. Run [this Swift code for iOS](https://github.com/bbookman/FunSnap) 
2. Click the Creative button, 
## Result
An error will occur

```
Snap Kit Server responded with an unexpected status code.

2018-09-14 15:22:22.249561-0700 FunSnap[7881:4578160] [SnapKit] path=/v1/sdk/metrics/operational headers_subset={

    "X-Cloud-Trace-Context" = "D55DD084290C4941BB1149CE33521F98/0;o=1";
```
# Root Cause
No IOS BUNDLE ID entry is provided in the developer portal at kit.snapchat.com

# Resolution
Enter the IOS BUNDLE ID