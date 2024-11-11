# Project Coding Standards

## Overview

The Project Coding Standards are designed to ensure that our code remains consistent, readable, and easy to maintain. These standards are based on practices already used in the project, helping us maintain quality without adding complexity. The standards focus on **Separation of Concerns**, **Consistent Naming**, **Basic Formatting**, and **Comments**.

## Key Coding Standards

### 1. Separation of Concerns in File Structure

Each file is dedicated to a specific purpose or functionality, which helps keep the code modular and organized.

- **Single Responsibility**: Each file should handle one type of functionality or action. This separation ensures that each file is focused and easy to understand.
- **Naming for Clarity**: File names should clearly describe their purpose, using lowercase with hyphens to separate words.

**Examples**

- `add-admin.php` handles adding an admin.
- `delete-category.php` is dedicated to deleting a category.
- `manage-orders.php` is used for managing orders.

### 2. Consistent Naming

Clear, descriptive naming conventions make code easier to read and maintain.

- **Variables**: Use lowercase with underscores (snake_case) for variable names to indicate purpose clearly.
- **Functions**: Use verbs in function names to describe the action they perform.
- **Files**: Use lowercase letters with hyphens to separate words in file names.

#### Examples

*   **Variable**:
    

$user\_name = "John";

$total\_amount = 250;

**Function**:function get\_user\_by\_id($user\_id) {

// Code here...

}

**File**:

*   add-user.php
    
*   delete-category.php
    
*   manage-orders.php