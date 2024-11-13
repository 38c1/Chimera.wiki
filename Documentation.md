# Documentation

Here, you will learn how to use **Chimera**. This also contains a special section for useful code not yet integrated fully into **Chimera**.


***

## Authentication

Currently, **Chimera** only supports authenticating through `session_id`. This is partially due to the fact that **Chimera** is built for high pressure environments that may be rate limited by the Scratch API. It would not make sence adding it because environments like that cannot authenticate through username and password.

#### Authenticating through `session_id` (Includes `project_id`)

To authenticate through your `session_id`, you can copy this simple code and paste it into your script.

```
import requests
import time

# Load and execute chimera.py from URL
exec(requests.get("https://raw.githubusercontent.com/38c1/Chimera/refs/heads/main/chimera/chimera.py").text)

cloud = Chimera(
        project_id="ENTER_YOUR_PROJECT_ID",
        session_id="ENTER_YOUR_SESSION_ID",
        username="ENTER_YOUR_USERNAME"
)

# cloud.get_var("CloudVariable1"))
# cloud.set_var("CloudVariable2"))
```
**Note**: Chimera will eventually switch to a package. Once that happens, you will need to update your code to adjust to the change.

***