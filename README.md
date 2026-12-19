# Budgeo design

The mocks of Budgeo's views, in light and dark. Invented data only: no real account, amount,
payee or name.

## Layout

- **`views/<view-id>/`**: the current mock of a view, one image per state and theme:
  `<state>-light.png` and `<state>-dark.png` (for example `empty-light.png`).
- **`proposals/<issue>/`**: a proposed change, named by the issue that asks for it, until
  the owner validates it. A validated proposal replaces the files of `views/<view-id>/`;
  git keeps the earlier ones.

A view ID is the same here, in the view's frontend spec (`surfaces/frontend/<view-id>.md`
in the spec repository) and in the code.

## Views

<!-- views -->
| View | Current mock | Spec |
|---|---|---|
| `accounts` | [views/accounts/](views/accounts/) | docs/spec/README.md § accounts |
| `categories` | [views/categories/](views/categories/) | docs/spec/README.md § categories |
| `import` | [views/import/](views/import/) | docs/spec/README.md § import |
| `migration` | [views/migration/](views/migration/) | docs/spec/README.md § migration |
| `payees` | [views/payees/](views/payees/) | docs/spec/README.md § payees |
| `shell` | [views/shell/](views/shell/) | docs/spec/README.md § shell |
| `shortcuts` | [views/shortcuts/](views/shortcuts/) | docs/spec/README.md § shortcuts |
| `transactions` | [views/transactions/](views/transactions/) | docs/spec/README.md § transactions |
<!-- /views -->
