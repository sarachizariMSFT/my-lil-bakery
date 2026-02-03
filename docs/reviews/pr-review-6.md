PR Review 6: Signup/profile email normalization & error handling

Review summary
The signup and profile update routes are close, but a couple of small data hygiene issues can lead to duplicate accounts and brittle error handling. These are quick fixes and localized to the API routes.

Overall recommendation
Request changes.

Inline comments

File: `app/api/auth/signup/route.ts`

- Severity: medium
- Comment:
  Emails should be normalized (trim + lowercase) before lookup and write. Otherwise `Name@Example.com` and `name@example.com` can diverge depending on DB collation.

```11:23:app/api/auth/signup/route.ts
    const validatedData = signUpSchema.parse(body)
    const { name, email, password, address, dateOfBirth } = validatedData

    const existingUser = await prisma.user.findUnique({
      where: { email },
    })
```

- Severity: low
- Comment:
  The unique constraint handler relies on string matching. Prefer `Prisma.PrismaClientKnownRequestError` with `code === "P2002"` for stability across Prisma versions.

```72:77:app/api/auth/signup/route.ts
    if (error instanceof Error && error.message.includes('Unique constraint')) {
      return NextResponse.json(
        { error: "A user with this email already exists" }, 
        { status: 400 }
      )
    }
```

File: `app/api/profile/route.ts`

- Severity: medium
- Comment:
  Normalize `validatedData.email` before comparing to `session.user.email` and before uniqueness checks. This prevents duplicates that differ only by case/whitespace.

```55:66:app/api/profile/route.ts
    if (validatedData.email && validatedData.email !== session.user.email) {
      const existingUser = await prisma.user.findUnique({
        where: { email: validatedData.email },
      })
      if (existingUser && existingUser.id !== session.user.id) {
        return NextResponse.json(
          { error: "This email is already in use by another account" },
          { status: 400 }
        )
      }
    }
```

- Severity: low
- Comment:
  Same for profile updates: use Prisma error codes instead of string matching.

```124:129:app/api/profile/route.ts
    if (error instanceof Error && error.message.includes("Unique constraint")) {
      return NextResponse.json(
        { error: "This email is already in use by another account" },
        { status: 400 }
      )
    }
```

Tests
- Signup: email stored in lowercase; duplicate detection is case-insensitive.
- Profile update: changing email to an existing address (different case) returns 400.
