PR Review 5b: Auth button UX polish

Review summary
Auth button is close, but a couple of small UX items could reduce friction for new users and make the menu more resilient. These are quick changes and localized to the auth button.

Overall recommendation
Request changes.

Inline comments

File: `components/auth-button.tsx`

- Severity: medium
- Comment:
  `Sign Up` should not call `signIn()` directly. It should navigate to `/auth/signup` so new users land on the correct form. Consider using a `Link` or `router.push` instead.

```24:31:components/auth-button.tsx
  if (!session) {
    return (
      <div className="flex items-center gap-2">
        <Button variant="ghost" onClick={() => signIn()}>
          Sign In
        </Button>
        <Button onClick={() => signIn()}>Sign Up</Button>
      </div>
    )
  }
```

- Severity: low
- Comment:
  `userInitials` can include empty characters when the name has extra spaces. Trimming and filtering empty segments avoids weird initials like "".

```35:42:components/auth-button.tsx
  const userInitials =
    session.user?.name
      ?.split(" ")
      .map((n) => n[0])
      .join("")
      .toUpperCase() ||
    session.user?.email?.[0]?.toUpperCase() ||
    "U"
```

Tests
- UI test: `Sign Up` navigates to `/auth/signup`.
- Unit test: `userInitials` handles extra whitespace in names.