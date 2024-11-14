Here, you will learn how to use **Chimera**. This also contains a special section for useful code not yet integrated fully into **Chimera**.


***

## Authentication

Currently, **Chimera** only supports authenticating through `session_id`. This is partially due to the fact that **Chimera** is built for high pressure environments that may be rate limited by the Scratch API. It would not make sence adding it because environments like that cannot authenticate through username and password.

### Authenticating through `session_id` (Includes `project_id`)

To authenticate through your `session_id`, you can copy this simple code and paste it into your script.

```python
from chimera import Chimera

cloud = Chimera(
        project_id="ENTER_YOUR_PROJECT_ID",
        session_id="ENTER_YOUR_SESSION_ID",
        username="ENTER_YOUR_USERNAME"
)
```
**Note**: Chimera will eventually switch to PyPI. Once that happens, you will need to update your code to adjust to the change.

### Connection check

Below checks if connection worked.
```python
if not cloud.connect():
            raise Exception("Failed to establish initial connection")
```

***

## Variables

### Get variable

Below gets the value of CloudVariable1. (It gets this from logs)
```python
cloud.get_var("CloudVariable1")
```

### Set variable

Below sets the value of CloudVariable2 to 123. (Note: The value needs to be a string but still can't be anything other than a number.)
```python
cloud.set_var("CloudVariable2", "123")
```

***

## Encode/Decode

### Cipher

The index of characters converted to numbers.
```python
cipher = [None] * 10 + list('abcdefghijklmnopqrstuvwxyz1234567890-_:') # Change this alphabet to whatever characters you want.
```

### Encoding

Decodes letters into numbers.
```python
def encode(text):
    return ''.join(str(cipher.index(c)) for c in text.lower())
```

### Decoding

Decodes numbers into letters.
```python
def decode(numbers):
    result = ''
    i = 0
    try:
        while i < len(numbers):
            num = int(numbers[i:i+2])
            result += cipher[num]
            i += 2
        return result
    except Exception as e:
        print(f"Error decoding: {e}")
        return None
```