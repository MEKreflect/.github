## Summary

Describe the concrete change and the problem it resolves.

## Verification

Provide the exact local commands run and their observed outputs:

```sh
# Example
PYTHONDONTWRITEBYTECODE=1 python3 -I -B -m unittest discover -s tests -v
```

## Checklist

- [ ] Changes are scoped cleanly and tested offline where applicable.
- [ ] Zero temporary build files, `__pycache__`, `.pyc`, or credential material added.
- [ ] Security-sensitive changes include paired negative controls and regression tests.
- [ ] Public documentation matches verified behavior accurately.
