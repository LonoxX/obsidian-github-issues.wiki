# Template Logic

This page documents the advanced template logic features: conditional blocks with if/elif/else, value mappings, and dynamic project fields.

## If/Elif/Else Blocks

For more complex conditions, use `{% if %}` blocks with comparison operators.

### Syntax

```
{% if variable operator "value" %}
  Content if true
{% elif variable operator "value" %}
  Content if this is true instead
{% else %}
  Fallback content
{% endif %}
```

`{% elif %}` and `{% else %}` are optional. You can chain multiple `{% elif %}` blocks.

### Operators

| Operator       | Description        | Example                         |
| -------------- | ------------------ | ------------------------------- |
| `==`           | Equals             | `status == "open"`              |
| `!=`           | Not equals         | `status != "closed"`            |
| `contains`     | Contains substring | `labels contains "bug"`         |
| `not contains` | Does not contain   | `labels not contains "wontfix"` |

Values can be wrapped in double `"` or single `'` quotes.

### Combining Conditions

Use `and` / `or` to combine multiple conditions. `and` binds tighter than `or`.

```
{% if status == "open" and labels contains "urgent" %}
  Urgent open issue!
{% endif %}

{% if type == "issue" or type == "pr" %}
  GitHub item
{% endif %}
```

### Examples

**Status-dependent content:**

```markdown
{% if status == "open" and assignee != "" %}
Assigned to {assignee}
{% elif status == "open" %}
Awaiting assignment
{% else %}
This issue is closed.
{% endif %}
```

**PR merge status:**

```markdown
{% if merged == "true" %}
This PR was merged on {mergedAt}.
{% elif status == "open" %}
This PR is still open.
{% else %}
This PR was closed without merging.
{% endif %}
```

**Label-based formatting:**

```markdown
{% if labels contains "bug" %}
**Bug Report**
{% elif labels contains "feature" %}
**Feature Request**
{% elif labels contains "docs" %}
**Documentation**
{% else %}
**General Issue**
{% endif %}
```

## Value Mappings

Map variable values to custom output using pipe syntax.

### Syntax

```
{variable|match1:output1|match2:output2|*:default}
```

### Rules

- Each rule is `key:output`, separated by `|`
- Use `*` as a wildcard for the default/fallback value
- The first matching rule wins
- If no rule matches and no wildcard is set, the original value is used

### Examples

**Status mapping:**

```markdown
Status: {status|open:Active|closed:Done}
```

**Priority mapping:**

```markdown
Priority: {project_priority|High:Critical|Medium:Normal|Low:Minor|\*:Unset}
```

**Type labels:**

```markdown
{type|issue:Issue|pr:Pull Request}
```

**Boolean values:**

```markdown
Merged: {merged|true:Yes|false:No}
```

## Dynamic Project Fields

Access any custom field from your GitHub Project by name using `{project_field:FieldName}`.

### Syntax

```
{project_field:FieldName}
```

Replace `FieldName` with the exact name of your custom project field (case-sensitive).

### Example

If your GitHub Project has custom fields like "Effort", "Sprint Goal", or "Team":

```markdown
- **Effort:** {project_field:Effort}
- **Sprint Goal:** {project_field:Sprint Goal}
- **Team:** {project_field:Team}
```

This works with all project field types: text, number, date, single select, iteration, and more. See also the `{project_fields}` variable for a YAML dump of all custom fields.

---

See also:

- [[Template-Variables]] - All available template variables
- [[Content-Templates]] - Custom content templates
- [[Example-Templates]] - Ready-to-use template examples
