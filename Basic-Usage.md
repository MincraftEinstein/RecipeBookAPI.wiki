# Creating a Custom Recipe Book

The first step in creating a custom recipe book is to make a registry for your mod this is done by calling the `create` method in `RecipeBookRegistry` and passing in your mod ID.
```java
public class ExampleRecipeBook {
   private static final RecipeBookRegistry REGISTRY = RecipeBookRegistry.create(ExampleMod.MOD_ID);
}
```

## Recipe Book Categories

Categories are the tabs along the side of the recipe book in the game. Categories are created by making a new value in an enum that implements the `RecipeBookCategoryEnum` interface.

```java
public enum ExampleRecipeBookCategories implements RecipeBookCategoryEnum {
   EXAMPLE_CATEGORY("example_category", new ItemStack(Items.DIAMOND));

   private final String name;
   private final ItemStack[] iconStacks;

   ExampleRecipeBookCategories(String name, ItemStack... iconStacks) {
      this.name = name;
      this.iconStacks = iconStacks;
   }

   @Override
   public String getName() {
      return name;
   }

   @Override
   public ItemStack[] getIconStacks() {
      return iconStacks;
   }
}
```

There is a maximum limit of 5 categories per [Recipe Book Type](#recipe-book-types) and 2 icon ItemStacks per category. The 'search' category, usually the first tab in the book, is automatically created, making for a total of 6 categories per book.

## Recipe Book Types

Recipe Book Types contain the Recipe Type and the categories for the recipe book itself, so you will need one for every Recipe Type you want a custom book for. The categories enum can be reused, however. To create a Recipe Book Type call the `registerType()` on the `REGISTRY` variable we made earlier and pass in a supplier of our Recipe Type and finally the `values()` enum array of our categories enum. If you are using Forge's RegistryObjects you can just pass them in directly as they implement Supplier.

```java
public class ExampleRecipeBook {
   private static final RecipeBookRegistry REGISTRY = RecipeBookRegistry.create(ExampleMod.MOD_ID);

   public static final RecipeBookTypeHolder EXAMPLE_TYPE = REGISTRY.registerType("example_type", ExampleRecipesTypes.EXAMPLE_RECIPE_TYPE, ExampleRecipeBookCategories.values());
}
```

# Using a Custom Recipe Book

## Menus
In the menu class for the Container of your Recipe Type replace `AbstractContainerMenu` with `RecipeBookMenu` and implement the new methods. In the `getRecipeBookType()` method reference your Recipe Book Type and call `getType()` on it.

| Methods                                                 | Usages  |
| ------------------------------------------------------- | ------- |
| fillCraftSlotsStackedContents(StackedContents contents) | Should call `fillStackedContents` on your container |
| clearCraftingContent                                    | Clear items from the container. This should only clear slots that could be part of a recipe |
| recipeMatches(RecipeHolder<?> recipeHolder)             | Does the provided recipe match the contents of your container |
| getResultSlotIndex                                      | Return the index of the result slot for this menu |
| getGridWidth                                            | The width of the grid in slots, so a crafting table returns 3 |
| getGridHeight                                           | The height of the grid in slots, so a crafting table returns 3 |
| getSize                                                 | The number of slots in the recipe book is allowed to control in this menu |
| getRecipeBookType                                       | The recipe book type for this menu. Example below |
| shouldMoveToInventory(int slot)                         | Can the recipe book move items from the player's inventory to the container when a recipe is clicked |


```java
@Override
public RecipeBookType getRecipeBookType() {
   return ExampleRecipeBook.EXAMPLE_TYPE.getType();
}
```

## Recipe Book Components
A Recipe Book Component is the menu box on the screen to the left of the inventory and manages the tabs and ghost recipes. The simplest implementation just sets up the ghost recipes and lets vanilla Minecraft do the rest. Start by making a class that extends `RecipeBookComponet` and override `setupGhostRecipe()`. `setupGhostRecipe()` is used to tell the recipe book what ingredient goes to what slot on the menu

Here is an example of how the `setupGhostRecipe()` could be implemented
```java
public class ExampleRecipeBookComponent {

    @Override
    public void setupGhostRecipe(RecipeHolder<?> holder, List<Slot> slots) {
        Recipe<?> recipe = holder.value();
        ItemStack resultStack = recipe.getResultItem(minecraft.level.registryAccess());
        Slot resultSlot = slots.get(2);
        ghostRecipe.setRecipe(holder);
        ghostRecipe.addIngredient(Ingredient.of(resultStack), resultSlot.x, resultSlot.y);

        NonNullList<Ingredient> ingredients = recipe.getIngredients();
        Iterator<Ingredient> ingredientIterator = ingredients.iterator();
        for (int i = 0; i < ingredients.size(); ++i) {
            if (!ingredientIterator.hasNext()) {
                return;
            }

            Ingredient ingredient = ingredientIterator.next();
            if (!ingredient.isEmpty()) {
                Slot slot = slots.get(i);
                ghostRecipe.addIngredient(ingredient, slot.x, slot.y);
            }
        }
    }
}
```

## Screens
Coming soon

## Recipes
Make sure `isSpecial()` returns false. More Coming soon

## Category Serialization
Coming soon