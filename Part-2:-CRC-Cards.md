## Ingredient

### IngredientActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays the values stored in Ingredients gotten from IngredientList (via IngredientStorageController) | IngredientStorageController |
| Allows user to edit this ingredient | IngredientEditActivity |
| Updates ingredient data after edits | Ingredient |

### IngredientEditActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays ingredient data for editing | Ingredient |
| Validates and saves edits | IngredientStorageController |
| Sends updated values back to IngredientActivity | IngredientActivity |
