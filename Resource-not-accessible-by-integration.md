When you are trying to use this Action, it may fail with the following error message:

```
gh: Resource not accessible by integration (HTTP 403)
```

This occurs because the scheduled workflow doesn't have the correct permissions. [^1]

To fix it, simply add the "actions" permission with write access in your workflow file:

```yml
permissions:
  actions: write
```

[^1]: //docs.github.com/en/rest/authentication/permissions-required-for-github-apps#repository-permissions-for-actions