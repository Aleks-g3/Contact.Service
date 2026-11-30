# Security notes for contributors

## Do not commit secrets

Connection strings, database passwords, API keys, JWT/signing keys and other
credentials must **never** be committed to this repository. This is a public
repository; anything pushed here is considered exposed and must be rotated.

## Local configuration

Use `dotnet user-secrets` (per developer, stored outside the repo) or
environment variables instead of editing `appsettings.json`:

```powershell
# JWT signing key (required — the app fails fast at startup if unset)
dotnet user-secrets set "Authentication:JwtKey" "<your-long-random-key>"

# Connection string (LocalDB example)
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=ContactDatabase;Trusted_Connection=True;MultipleActiveResultSets=true"
```

The checked-in `appsettings.json` only contains an empty `Authentication:JwtKey`
and a LocalDB/trusted-connection placeholder. `Program.cs` throws a clear error
at startup when `JwtKey` is missing, so the app cannot silently run with a
weak/absent signing key.

`appsettings.*.local.json` and `.env` files are ignored by `.gitignore` and can
be used for machine-specific overrides.

## If you think a secret was committed

1. Rotate the credential immediately.
2. Treat it as compromised — do not rely on deleting the commit.
3. See the repository owner's secret-rotation and history-purge runbook.
