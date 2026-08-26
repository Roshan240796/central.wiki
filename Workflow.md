# Future Development Workflow

## Backend

```powershell
cd /home/e015293/projects/invoice-demo

git switch develop
git pull origin develop

# Make code changes, then test
DB_PASSWORD=inv_dba_passwd APP_ADMIN_PASSWORD=admin ./mvnw test

git add .
git commit -m "Describe backend change"
git push origin develop
```

## Flutter

```powershell
cd "$env:USERPROFILE\source\repos\invoice_mobile"

git switch develop
git pull origin develop

flutter analyze
flutter test

git add .
git commit -m "Describe Flutter change"
git push origin develop
```

## Create a Pull Request

After pushing changes:

1. Open the repository on GitHub.
2. Select **Compare & pull request**.
3. Set:

   * **base:** `main`
   * **compare:** `develop`
4. Add a title and description.
5. Open the pull request.
6. Review and test the changes.
7. Merge into `main` only when everything is working.

> GitHub calls this a **Pull Request**. “Merge Request” is commonly used by GitLab.

## Repository Links

* `inv-backend`
* `inv-flutter`

## Recommended Repository Rule

Protect the `main` branch and require Pull Requests before merging.
