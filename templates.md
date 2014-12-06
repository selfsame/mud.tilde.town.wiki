```
parse.template(s)
```

This transform a string containing handlebar(```{}```) templates.

It currently only supports {#color}, but will be used as a simple scripting language for customizing text on demand.

```python
parse.template("The {#green}cat{#reset} likes {#red}dogs{#reset}")
```