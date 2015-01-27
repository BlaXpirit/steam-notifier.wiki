Examples
========

### Skip topics with non-English letters

```python
if comment.kind == 'discussion':
    ...
    # Find letters or numbers that are not Latin
    if len(re.findall(r'\w(?<![a-zA-Z0-9_])', line, re.UNICODE)) >= 2:  # at least 2
        comment.mark_read()
        continue
```