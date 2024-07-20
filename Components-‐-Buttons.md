# Buttons
Buttons are interactive elements designed to trigger actions or toggle states within the user's current context. Each button must contain a label and can also include an icon. For icon-only buttons, the label should be visually hidden but accessible to assistive technology users to ensure inclusivity.

### When to Use Buttons:

* Use the Button component to initiate an action or toggle something within the current context of the user.
When to Avoid Using Buttons:

* If the action navigates the user to a new resource, taking them away from the current context, use a Link instead.
To represent state-persistent user actions, use a Toggle instead.

![Buttons](https://github.com/user-attachments/assets/73c2d50f-9fb9-42da-bf16-d5d65af5a53e)

# Pagination Buttons
**Pagination Buttons**

Pagination buttons are interactive elements designed to help users navigate through multi-page content. Each pagination button must contain a label, and can also include an icon. For icon-only pagination buttons, the label should be visually hidden but accessible to assistive technology users to ensure inclusivity.

**When to Use Pagination Buttons:**

- Use pagination buttons to navigate between different pages of content within the same context, such as moving from one page of search results to another.

**When to Avoid Using Pagination Buttons:**

- Avoid using pagination buttons if the action redirects the user to a completely different resource. In such cases, consider using a standard navigation link.
- If the navigation is within a single, dynamic page (e.g., switching between different sections within a single view), consider using tabs or anchor links instead.

![Pagination](https://github.com/user-attachments/assets/a2c89b99-745e-4db9-b182-0a89dd2fd941)

# Checkbox

Checkboxes are interactive elements used to allow users to select one or more options from a set. Each checkbox must contain a label to ensure clarity and accessibility. Checkboxes also support an indeterminate state, which indicates a mixed selection of sub-options within a group.

**When to Use Checkboxes:**

- Use checkboxes when you want users to select multiple options from a list.
- The indeterminate state can be used to represent a partial selection in a parent checkbox that controls child checkboxes.

**When to Avoid Using Checkboxes:**

- Avoid using checkboxes if only a single selection is allowed; use radio buttons instead.
- If the action is to trigger an immediate effect or action, consider using a button instead.

![checkbox](https://github.com/user-attachments/assets/cfd75742-cbf6-4f98-b934-c197a1f0d291)

# Radio Buttons

Radio buttons are interactive elements that allow users to select only one option from a set. Each radio button must contain a label to ensure clarity and accessibility.

**When to Use Radio Buttons:**

- Use radio buttons when you want users to select only one option from a list of mutually exclusive choices.

**When to Avoid Using Radio Buttons:**

- Avoid using radio buttons if multiple selections are allowed; use checkboxes instead.
- If the action is to trigger an immediate effect or action, consider using a button instead.

![radion buttons](https://github.com/user-attachments/assets/001dffd3-1f64-4d20-8919-27f279382653)

# Toggle

Toggle buttons are interactive elements used to represent state-persistent user actions, allowing users to switch between two states (e.g., on/off, active/inactive). Each toggle button must contain a label, and can also include an icon. For icon-only toggle buttons, the label should be visually hidden but accessible to assistive technology users to ensure inclusivity.

**When to Use Toggle Buttons:**

- Use toggle buttons to represent actions that persistently change the state of an element or setting.
- Toggle buttons are suitable for binary actions, such as turning a feature on or off.

**When to Avoid Using Toggle Buttons:**

- Avoid using toggle buttons for actions that do not maintain state persistence. In such cases, consider using standard buttons.
- If the action navigates the user to a new resource or page, use a link instead.

![toggles](https://github.com/user-attachments/assets/a9347cfe-d446-4929-9f62-ed9390de91d1)
