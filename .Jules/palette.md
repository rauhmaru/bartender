## 2026-06-17 - Adding aria-labels to dynamically generated form elements
**Learning:** Dynamic form elements like "remove ingredient" buttons in lists or tables, where typical labels are insufficient or not directly associated, require proper `aria-label` tags for screen readers to explain what item exactly is being interacted with. Relying only on visual indicators like "x" or generic titles might not convey the specific context to screen reader users without proper labeling.
**Action:** Always ensure that dynamically generated rows with actions (like delete, edit, or remove) contain descriptive text hidden from sight (using classes like `sr-only`) or use `aria-label` describing what is being targeted.

## 2024-06-25 - Using actionable empty states for better UX
**Learning:** Plain-text empty states (like "No products registered") leave users without clear guidance on what to do next. Users find it much easier to interact with the system when empty states include a clear Call-to-Action (CTA) that guides them to populate the empty list or section.
**Action:** Always leverage the existing `.cta-section` component instead of generic plain-text `.vazio` classes for major list views (like inventory or recipes) to provide clear, actionable next steps when the content is empty.
## 2024-07-09 - Context-aware inline confirmation dialogs

**Learning:** When using dynamic form elements or action buttons in lists/tables (like Edit/Remove), injecting dynamic data (like item names) directly into inline `onsubmit` event handlers (e.g., `return confirm('Remover {{ item.nome }}?')`) can lead to JavaScript syntax errors or injection vulnerabilities if the item name contains quotes or special characters.

**Action:** Always use context-aware inline confirmation dialogs by applying `data-*` attributes to hold the dynamic text (e.g., `data-name="{{ item.nome }}"`) and referencing it securely in the script via `this.getAttribute('data-name')`. Concurrently, enhance accessibility by applying templated `aria-label`s to the action buttons (e.g., `aria-label="Editar {{ item.nome }}"`).
