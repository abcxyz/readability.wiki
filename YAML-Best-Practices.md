# Quote all YAML strings!

```yaml
# Good
abc: 'xyz'
key1: '${{ env.VAL1 }}'

# Bad
foo: bar
key2: ${{ env.VAL2 }}
```