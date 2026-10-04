# Naming Conventions

We will follow standardized naming conventions throughout the codebase to maintain consistency, improve readability, and facilitate navigation and collaboration.

## Ticket/issue Naming
**Naming format:`RALLY-XXXX: Title`**<br>
Ticket IDs are assigned sequentially, starting from **RALLY-1: Title**

## Branch Names
Branch names use one of the following three prefixes to indicate the purpose of the work:<br>
* `feature/` — For implementing new features or enhancements.
* `bug/` — For fixing bugs or resolving existing issues.
* `doc/` — For documentation-related changes.

In addition to making branches easier to identify and organize, these prefixes will allow us to configure GitHub Actions and automate specific workflows based on branch types in the future.

**Naming format:** &lt;prefix&gt;/&lt;ticket-ID&gt;

```
Frontend for login page ❌
RALLY-1024 ❌
feature/RALLY-1024 ✅
bug/RALLY-1025 ✅
doc/RALLY-1026 ✅
```