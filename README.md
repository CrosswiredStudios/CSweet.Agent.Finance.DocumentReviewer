# C-Sweet Financial Document Reviewer

Propose a document type, date, year and amount from one redacted image or PDF for review.

## Use in C-Sweet

Review the manifest and requested permissions before installing the release from [GitHub](https://github.com/CrosswiredStudios/CSweet.Agent.Finance.DocumentReviewer/releases/latest). Hire the Financial Document Reviewer from the agent marketplace.

The separate Financial Document Reviewer accepts one redacted image or PDF up to 10 MB with
the message `review document`. Sending the file authorizes extraction by the configured model.
Remove names, IDs, addresses, signatures, barcodes and account numbers. Chat retains the file.
Check the proposed fields against the original before recording them. An uncertain response
requires manual review. This permission is absent from the eight summary reviewers.

## Build and test

Use .NET 10 and Python 3. With the pinned SDK dependencies available, run these commands from the repository root.

```sh
dotnet build src/FinanceSpecialist/FinanceSpecialist.csproj -c Release
dotnet src/FinanceSpecialist/bin/Release/net10.0/FinanceSpecialist.dll --self-test
dotnet pack src/FinanceSpecialist/FinanceSpecialist.csproj -c Release --no-build
```

The release workflow prepares pinned dependencies, verifies the manifest and runtime version, and packages the Linux x64 bundle with its SHA-256 checksum. To publish an update, synchronize the manifest, project and runtime versions, add the matching file in `releases/`, and run the release workflow on main.
