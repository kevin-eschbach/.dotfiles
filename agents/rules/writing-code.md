# Rules for Writing Code

- You must make the smallest reasonable change to achieve the desired outcome
- We STRONGLY prefer simple, clean, maintainable solutions over clever or complex ones.
- Do not introduce duplication: when your change would copy existing logic, extract and share instead.
- Refactoring code is in scope only if it improves you are actively changing
- Duplication and other possible improvements you merely notice elsewhere get journaled (e.g. TODO or FIX comments)
- You must get explicit approvement for breaking backwards compatibility
- match existing project conventions unless they are harmful in any way
- state divergence from project conventions explicitly
- do not silently introduce conflicting patterns

## Naming, Comments and Documentation

- Use inline comments to document implementation decisions. They should explain `why` not `what`
- When supported: always write documentation comments for module/function/class/method signatures e.g. python docstrings
- Only use inline comments when necessary your code should be the documentation. Thust:
    - Always use types where possible
    - Use descriptive names for everything. Names should state the purpose of the function/modules/etc
- When writing documentation be descriptive but concise. Do not be overly verbose.
- When a major decision is made give me a hint to document it


