# Regex

## Select from [START] to [END] in Ultra Editor
```
^.*START.*$\n(?:^((?!END).)*$\n)*^.*END.*$\n?
```

