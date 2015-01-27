Examples
========

### Skip topics with non-English letters

```python
if comment.kind == 'discussion':
    ...
    # Find letters or numbers that are not Latin
    matches = re.findall(r'\w(?<![a-zA-Z0-9_])', comment.title, re.UNICODE)
    if len(matches) >= 2:  # at least 2
        comment.mark_read()
        continue
```