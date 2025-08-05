# Call Graph Analysis Report

**Generated on:** 2025-08-05 12:30:41

## Initial Functions

- `*github.com/openshift-online/ocm-sdk-go/logging.GlogLogger.Error`
- `*github.com/openshift-online/ocm-sdk-go/logging.GlogLogger.Fatal`

## Call Graph Summary

No call relationships found.

## Function Code Details

### *github.com/openshift-online/ocm-sdk-go/logging.GlogLogger.Error

**Code Chunks:**

#### Chunk 1
- **File:** `/home/vsunku/DEV/assisted-installer/vendor/github.com/openshift-online/ocm-sdk-go/logging/glog_logger.go`
- **Import Package:** `N/A`
- **Symbol Name:** `N/A`

```go
func (l *GlogLogger) Error(ctx context.Context, format string, args ...interface{}) {
	if github.com/golang/glog.V(l.errorV) {
		msg := fmt.Sprintf(format, args...)
		github.com/golang/glog.ErrorDepth(1, msg)
	}
}
```

---

### *github.com/openshift-online/ocm-sdk-go/logging.GlogLogger.Fatal

**Code Chunks:**

#### Chunk 1
- **File:** `/home/vsunku/DEV/assisted-installer/vendor/github.com/openshift-online/ocm-sdk-go/logging/glog_logger.go`
- **Import Package:** `N/A`
- **Symbol Name:** `N/A`

```go
func (l *GlogLogger) Fatal(ctx context.Context, format string, args ...interface{}) {
	msg := fmt.Sprintf(format, args...)
	// #nosec G104
	github.com/golang/glog.ErrorDepth(1, msg)
	os.Exit(1)
}
```

---

