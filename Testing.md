# Testing

Install Pester 5 (for example `Save-LocalPSModule -Name Pester -RequiredVersion 5.7.1` and add its path to `PSModulePath`; Pester 3 is incompatible), then run in PowerShell 7 and Windows PowerShell 5.1:

```powershell
.\Test-Toolkit.ps1
```

Tests use temporary fixtures and mocks; they install nothing and change no real settings. The script exits with `1` if any test fails.
