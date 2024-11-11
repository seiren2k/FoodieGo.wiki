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

**Examples**

**Variable:**

```php
$user_name = "John";
$total_amount = 250;
```php

Function

function get_user_by_id($user_id) {
    // Code here...
}

File

    add-user.php
    delete-category.php
    manage-orders.php

3. Basic Formatting

Consistent formatting makes the code easy to read and reduces errors.

    Indentation: Use 4 spaces per level. Avoid tabs to maintain consistency.
    Spacing: Add spaces around operators (=, +, ==) to improve readability.
    Braces: Place opening braces { on the same line as the statement.

Examples

    Indentation:

if ($is_active) {
    echo "User is active";
}

Spacing:

$a = 5;
$b = 10;
$sum = $a + $b;

Braces:

    function add_numbers($num1, $num2) {
        return $num1 + $num2;
    }

4. Comments

Comments clarify code without cluttering it. We use them to explain function purposes or complex sections only.

    Function Comments: Use comments to briefly explain the purpose of a function and its parameters.
    Inline Comments: Use inline comments to explain non-obvious lines of code.

Examples

    Function Comment:

// Calculate total price of items in cart
function calculate_total_price($items) {
    return array_sum($items);
}

Inline Comment:

$discount = $price * 0.1;  // 10% discount calculation