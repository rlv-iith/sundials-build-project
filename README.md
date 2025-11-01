# SUNDIALS Build Project

This repository documents the process of building the SUNDIALS library with SuperLU support on Linux, as requested by Professor Venkat Subramanian.

## Status
*   [x] SuperLU dependency build successful.
*   [x] SUNDIALS build with SuperLU integration successful.
*   [x] Verification successful by running the `cvRoberts_dns` example.
*   [ ] Next Step: Investigate PARDISO integration.

## How to Use
1.  Clone this repository.
2.  Make the build script executable: `chmod +x build.sh`
3.  Run the build script: `./build.sh`

The script will download and build the libraries. A key test executable can then be run via:
`./sundials/build/examples/cvode/serial/cvRoberts_dns`
