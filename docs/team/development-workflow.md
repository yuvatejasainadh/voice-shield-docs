# Development Workflow & Principles

All contributors should use feature branches and reviewed integration changes.

## 1. Git Workflow

```powershell
# Update main
git switch main
git pull origin main

# Create a feature branch
git switch -c feat/your-feature-name

# Implement changes and run relevant unit & integration tests

# Commit reviewed files
git add <files>
git commit -m "feat: describe your changes"

# Push feature branch
git push -u origin feat/your-feature-name
```

---

## 2. Development Principles

1. Preserve existing API contracts.
2. Keep model services independently deployable.
3. Avoid unnecessary cross-service dependencies.
4. Add unit tests for new functionality.
5. Validate integration behavior.
6. Update documentation alongside architectural changes.
7. Review Docker configuration before merging.
8. Never commit secrets, credentials, private audio, or unapproved model binaries.
9. Do not reintroduce removed VMC or AASIST services.
10. Keep **PellaV2** as the sole deepfake detection model.
