# Contributing to awesome-africa-dev

> **EN**: How to contribute to this repository.
> **FR**: Comment contribuer à ce repository.

Thank you for your interest in contributing to awesome-africa-dev!

---

## Comment Contribuer / How to Contribute

There are 4 ways to contribute:

1. **Pull Request**: Add resources directly
2. **Issue**: Propose new resources
3. **Discussion**: Discuss ideas
4. **Documentation**: Improve docs

---

## Critères d'Acceptation / Acceptance Criteria

For a resource to be accepted, it must meet:

- [ ] **Free tier available** OR **Affordable pricing**
- [ ] **Covers ≥1 African country**
- [ ] **Has online documentation**
- [ ] **Active link** (maintained <2 years)
- [ ] **Working SDK** (if listed)

### Mandatory Fields

| Field | Description |
|--------|------------|
| Name | Resource name |
| URL | Official website |
| Category | Payment/API/Template/Localization/Maps |
| Countries | African countries covered |
| Description | 1-sentence description |
| Docs | Link to documentation |
| Free Tier | Yes/No |

### Optional Fields

| Field | Description |
|--------|------------|
| Flutter SDK | Yes/No/Partial |
| JS SDK | Yes/No/Partial |
| API Type | REST/GraphQL/SOAP |

---

## Format des Entrées / Entry Format

### README Addition

```markdown
**[Resource Name](URL)** — Short description.
`Pays:` Country1, Country2 | `Docs:` [Link](URL) | `SDK Flutter:` Yes | `SDK JS:` Yes
```

### Category File Addition

Create a new file in `docs/[category]/` with:
- Complete guide
- Code examples
- Integration steps

---

## Comment Ouvrir une PR / How to Open a PR

### 1. Fork the Repository

Click the "Fork" button on GitHub.

### 2. Clone your Fork

```bash
git clone https://github.com/YOUR_USERNAME/awesome-africa-dev.git
cd awesome-africa-dev
```

### 3. Create a Branch

```bash
git checkout -b add-resource-NAME
```

### 4. Make Changes

Edit the README.md or add documentation.

### 5. Commit

```bash
git add .
git commit -m "Add RESOURCE_NAME - short description"
```

### 6. Push

```bash
git push origin add-resource-NAME
```

### 7. Open Pull Request

Go to GitHub and open a PR with:
- Clear title
- Description of changes
- Reference to related issues

---

## Comment Signaler un Lien Mort / How to Report Dead Links

### Option 1: Issue

```markdown
**Dead Link Report**

- Resource: [Name](URL)
- Problem: Link not working
- Last checked: Date
```

### Option 2: PR Fix

```bash
git checkout -b fix-dead-link-RESOURCE
# Update the link
git commit -m "Fix dead link for RESOURCE"
git push origin fix-dead-link-RESOURCE
```

---

## Proposer une Nouvelle Catégorie / Propose New Category

### Requirements

1. Minimum 5 resources for the category
2. Each resource must meet acceptance criteria
3. Include complete documentation

### Process

1. Open an Issue with:
   - Category name
   - Description
   - List of resources (with URLs)

---

## Format de Commit / Commit Format

We follow [Conventional Commits](https://conventionalcommits.org):

```
feat: add RESOURCE_NAME
fix: update RESOURCE_LINK
docs: improve DOCUMENTATION
refactor: reorganize CATEGORY
```

---

## Questions / Questions

For questions about contributing:
- Open a [Discussion](https://github.com/africa-dev/awesome-africa-dev/discussions)
- Email: contact@africa-dev.com

---

## Remerciements / Acknowledgments

Thanks to all contributors!

- [Contributors List](https://github.com/africa-dev/awesome-africa-dev/graphs/contributors)

---

## License

MIT License - See [LICENSE](LICENSE)