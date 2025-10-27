# PwnRequest Exploitation Test

This is a test for PwnRequest vulnerability exploitation.

## Test Payload
```bash
# Simple test to verify workflow execution
echo "PwnRequest exploitation successful!" > /tmp/pwnrequest_success
echo "Workflow executed at: $(date)" >> /tmp/pwnrequest_success
ls -la /tmp/pwnrequest_success
```

## Test Details
- Test ID: 1761570005
- Timestamp: 2025-10-27T13:00:05.781590
- Repository: Harish4948/test
- Purpose: Verify pull_request_target workflow execution
