# Controller Endpoints

Controller endpoints are shared across modules. Endpoints within modules should leverage the endpoint classes described here.  If an endpoint class does not exist, one should be written and included within the pull request so that future modules can leverage it.

## Hierarchy

The endpoint definitions share NDFC API's hierarchy, with the top-level of this hierarchy located within the repo at:

`dcnm/plugins/module_utils/common/api/`

### Contents

Below shows the current hierarchy and contents.

```bash
arobel@AROBEL-M-G793 common % tree -I __\*__\* api
api
├── api.py
└── v1
    ├── configtemplate
    │   ├── configtemplate.py
    │   └── rest
    │       ├── config
    │       │   ├── config.py
    │       │   └── templates
    │       │       └── templates.py
    │       └── rest.py
    ├── fm
    │   └── fm.py
    ├── imagemanagement
    │   ├── imagemanagement.py
    │   └── rest
    │       ├── imagemgnt
    │       │   └── imagemgnt.py
    │       ├── imageupgrade
    │       │   └── imageupgrade.py
    │       ├── policymgnt
    │       │   └── policymgnt.py
    │       ├── rest.py
    │       └── stagingmanagement
    │           └── stagingmanagement.py
    ├── lan_fabric
    │   ├── lan_fabric.py
    │   └── rest
    │       ├── control
    │       │   ├── control.py
    │       │   ├── fabrics
    │       │   │   └── fabrics.py
    │       │   └── switches
    │       │       └── switches.py
    │       ├── inventory
    │       │   └── inventory.py
    │       └── rest.py
    └── v1.py

19 directories, 19 files
```

## Basic endpoint class structure

Let's look at how a basic class is structured.

### ``__init__()``


```python
class EpNewEndpoint:
    """
    <markdown description (see more below)>
    """
    def __init__(self):
        super().__init__()
        self.class_name = self.__class__.__name__
        self.log = logging.getLogger(f"dcnm.{self.class_name}")
        self.required_properties = set()
        self.required_properties.add("fabric_name")
        self._build_properties()
        msg = "ENTERED api.v1.path.to.endpoint."
        msg += f"EpNewEndpoint.{self.class_name}"
        self.log.debug(msg)

    def _build_properties(self):
        self.properties = {}
        self.properties["fabric_name"] = None
        self.properties["verb"] = "POST"
```

Above, we have:

1. Added a docstring (see [docstrings](https://github.com/allenrobel/dcnm_collection_developer_guide/wiki/docstrings) for details).
2. Called ``super().__init__()`` since we are very likely a subclass of a class higher up the API hierarchy.
3. Assigned ``self.class_name`` (which can be used within modules to verify that the correct class is being accessed).
4. Initialized a logger under the namespace ``dcnm.EpNewEndpoint``
5. Add any required (mandatory) properties to a ``set()`` for later validation.  In this case, ``fabric_name``.
6. Logged a debug message indicating that the class has been entered.
7. Set the ``verb`` for this endpoint to ``POST``

### Class properties

All endpoint classes must contain the following properties.

- ``path``
  - The API path for this endpoint.
- ``verb``
  - The verb used by this endpoint
    - ``DELETE``
    - ``GET``
    - ``POST``
    - ``PUT``

### Other class content

All other content in an endpoint class is dedicated to building the path returned by ``path``.  This may include other properties to define and enable/disable things such as query-strings, and ``path`` content.

For example, if the endpoint path includes a fabric name, you'll likely include a mandatory property (both setter and getter) that allows the caller the set the fabric name, and class methods to retrieve the fabric name.  The ``path`` getter would then check that the fabric name is set and throw a ``ValueError`` if it's not set.

```python
    def _build_path(self):
        """
        ### Summary
        Build the endpoint path.

        ### Raises
        None

        ### Notes
        - self.fabrics is inherited from our parent class.
        """
        return f"{self.fabrics}/{self.fabric}/whateverEndpoint

    @property
    def path(self):
        """
        ### Summary
        Return the endpoint path.

        ### Raises
        - ``ValueError`` if ``fabric_name`` is not set.
        """
        if self.fabric_name is None and "fabric_name" in self.required_properties:
            msg = f"{self.class_name}.{method_name}: "
            msg += "fabric_name must be set prior to accessing path."
            raise ValueError(msg)
        return self._build_path()

    @property
    def verb(self):
        """
        ### Summary
        Return the endpoint verb

        ### Raises
        None
        """
        return self.properties["verb"]

    @property
    def fabric_name(self):
        """
        ### Summary
        The fabric name required by the endpoint

        ### Raises
        - setter: ``ValueError`` if fabric_name is not valid.
        """
        return self.properties["fabric_name"]

    @fabric_name.setter
    def fabric_name(self, value):
        method_name = inspect.stack()[0][3]
        try:
            self.conversion.validate_fabric_name(value)
        except (TypeError, ValueError) as error:
            msg = f"{self.class_name}.{method_name}: "
            msg += f"{error}"
            raise ValueError(msg) from error
        self.properties["fabric_name"] = value
```