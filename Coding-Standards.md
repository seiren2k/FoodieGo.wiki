# Project Coding Standards

These coding standards are based on practices already present in the project, helping us maintain consistency and readability without introducing new requirements.

---

## 1. Separation of Concerns in File Structure

Each file is dedicated to a specific purpose or functionality, which helps keep the code modular and organized.

### Guidelines
- **Single Responsibility**: Each file should handle one type of functionality or action. This separation ensures that each file is focused and easy to understand.
- **Naming for Clarity**: File names should clearly describe their purpose, using lowercase with hyphens to separate words.

### Examples
- `add-admin.php` handles adding an admin.
- `delete-category.php` is dedicated to deleting a category.
- `manage-orders.php` is used for managing orders.

---

## 2. Consistent Naming

Clear, descriptive naming conventions make code easier to read and maintain.

### Guidelines
- **Variables**: Use lowercase with underscores (`snake_case`) for variable names to indicate purpose clearly.
- **Functions**: Use verbs in function names to describe the action they perform.
- **Files**: Use lowercase letters with hyphens to separate words in file names.

### Examples
- **Variable**:
  ```php
  $user_name = "John";
  $total_amount = 250;

- **Function**:
  ```php
  function get_user_by_id($user_id) {
    // Code here...
  }

- **File**:
    - `add-admin.php` 
    - `delete-category.php` 
    - `manage-orders.php`