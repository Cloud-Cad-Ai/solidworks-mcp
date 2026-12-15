---
name: solidworks-api
description: Look up a SolidWorks API member and call it. Does not search the open model.
---

`search_api` searches the reflected catalog. Hits are name and kind only. Call `describe_api` on one member for the signature. Call `lookup_api_help` when the signature has several overloads or an integer flag. Skip that lookup when the signature is already known and reliable.

`invoke` is a first-class way to call SolidWorks APIs. Use it directly when it fits. A prior named-tool attempt is not required.
