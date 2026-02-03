PR Review 5: Auth button sign-in / sign-up UX

Review summary
The auth menu is solid, but the sign-in and sign-up entry points are wired to the same action. 

Overall recommendation
Request changes.

Inline comments

File: `components/auth-button.tsx`

- Severity: medium
- Comment:
  The “Sign Up” button currently calls `signIn()` just like “Sign In”, which routes new users into the sign-in flow. Suggest routing to `/auth/signup` (via `Link`) or calling `signIn()` with a callback to that page, while keeping “Sign In” as `signIn()`.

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

Tests
- UI test: "Sign Up" should navigate to `/auth/signup`.
