## Pseudocode:
1. Get Ingredient name, _name_
2. SELECT * FROM Recipes \
INNER JOIN Ingredients \
ON Recipes.recipe_id = Ingredients.recipe_id \
WHERE Ingredients.ingredient_name= _name_
3. return output from database as a JSON Array to frontend
4. Display on frontend?