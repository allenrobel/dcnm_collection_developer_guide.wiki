# Class and method docstrings

## Contents

docstring content should be written using Markdown.  This allows VS Code and other code editors to render the docstring when you hover your mouse over a class or class instance, method, etc).  docstrings should include the following sections, in the order shown.

```python
class Myclass:
    """
    ### Summary
    A summary of what the class does.

    ### Raises
    A list of exceptions raised by the class.

    ### Path
    The api path(s) generated and returned by the ``path`` property.

    ### Verb
    The verb returned by the ``verb`` property.

    ### Description
    An optional section providing more detail about the class.

    ### Notes
    Any notes that a user of the class (or your future self) might need.

    ### Usage
    A usage example.
    """

    def build_path(self):
        """
        ### Summary
        Build the path.

        ### Raises
        - ``ValueError`` if fabric_name is not set.
        """
```
