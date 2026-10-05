We will follow standardized naming conventions throughout the codebase to maintain consistency, improve readability, and facilitate navigation and collaboration.

## Ticket/Issue & PR Title Naming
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

## Frontend Casing
Naming conventions follow standard React practices
* React components and component file names use **PascalCase**
```
<loginForm /> ❌
<login-form /> ❌
<LoginForm /> ✅
```
* Variables, functions, and event handlers use **CamelCase**
```
const full_name = "John Doe"; ❌
const fullName = "John Doe"; ✅
function HandleSubmit() {} ❌
function handleSubmit() {} ✅
```
* Fixed configuration constants use **UPPER_SNAKE_CASE**
```
const max_retries = 3; ❌
const MAX_RETRIES = 3; ✅
```

## Backend Casing
Naming conventions follow standard TypeScript practices
* File names use **kebab-case**
```
userService.ts ❌
user-service.ts ✅
```
* Variables, functions, methods, and properties use **camelCase**
```
const full_name = "John Doe"; ❌
const fullName = "John Doe"; ✅
function GetUserData() {} ❌
function getUserData() {} ✅
```
* Classes, types, and enums use **PascalCase**
```
class userService {} ❌
class UserService {} ✅
```
* Fixed configuration constants use **UPPER_SNAKE_CASE**
```
const max_retries = 3; ❌
const MAX_RETRIES = 3; ✅
```