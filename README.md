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
| `accounts` | [views/accounts/](views/accounts/) | /home/phil/projects/Budgeo/docs/spec/README.md § accounts |
| `categories` | [views/categories/](views/categories/) | /home/phil/projects/Budgeo/docs/spec/README.md § categories |
| `import` | [views/import/](views/import/) | /home/phil/projects/Budgeo/docs/spec/README.md § import |
| `payees` | [views/payees/](views/payees/) | /home/phil/projects/Budgeo/docs/spec/README.md § payees |
| `shell` | [views/shell/](views/shell/) | /home/phil/projects/Budgeo/docs/spec/README.md § shell |
| `shortcuts` | [views/shortcuts/](views/shortcuts/) | /home/phil/projects/Budgeo/docs/spec/README.md § shortcuts |
| `transactions` | [views/transactions/](views/transactions/) | /home/phil/projects/Budgeo/docs/spec/README.md § transactions |
<!-- /views -->
