# Kiko's notes
## Python
### Template strings

```python
#!/usr/bin/python

from string import Template


def template_string_example():
    template = Template("My name is ${name}")
    result = template.substitute(name='kiko')
    print(result)


def main():
    print("MAIN")
    template_string_example()

if __name__ == "__main__":
    main()
```
