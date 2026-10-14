Prompt:

```
### CodeTrove Development Guidelines

- **Follow existing design:** Match the application's CSS, layout, component structure, fonts, colors, spacing, buttons, links, anchors, icons, and responsive behavior.
- **Reuse existing components:** Follow established patterns from similar pages/tools. Avoid duplicate components, unnecessary dependencies, and unrelated changes.
- **Consistent UI:** Keep headings, tabs, dropdowns, checkboxes, input/output panels, toolbars, and action buttons consistent with existing tools.
- **Functional actions:** Ensure every button, dropdown, checkbox, tab, copy action, clear/sample action, and conversion function works correctly. No placeholders or dummy handlers.
- **Complete options:** Include relevant algorithm selections, configuration fields, toggles, defaults, validation, and helpful error messages.
- **User experience:** Use clear labels, sensible defaults, tooltips where useful, keyboard accessibility, and mobile-friendly layouts.
- **Examples and guidance:** Include sample inputs/outputs and an expandable explanation of supported options, how they work, and when to use them.
- **Code quality:** Follow existing naming conventions, project architecture, linting rules, and error-handling patterns. Add dependencies only when necessary and compatible.
- **Navigation:** Register the new tool correctly in the existing Tools page, category, routes, menus, and internal links.
- **Security and correctness:** Validate inputs, handle edge cases, and use appropriate browser APIs/libraries. Never expose secrets or claim unsupported security guarantees.
- **Testing:** Check imports, dependencies, event handlers, build/lint errors, and regression risks. Do not claim tests passed unless actually verified.
- **Patch delivery:** Generate an incremental `.patch` against the latest project state and previous patches. Verify it using `git apply --check` and `git diff --check`.
- **Scope control:** Change only what is necessary for the requested feature. Preserve existing functionality and unrelated user changes.
- **Final response:** Provide the patch download link, exact patch application order and commands, a concise change summary, and any testing limitations.
```

Tip: After these guidelines, add your specific feature request, reference URLs, sample inputs/outputs, and expected behavior. This gives you a consistent starting prompt for every new CodeTrove tool.