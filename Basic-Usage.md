# Creating a Custom Recipe Book

The first step in creating a custom recipe book is to make a registry for your mod, this is done by calling the `create` method in `RecipeBookRegistry` and passing in your mod ID.
```java
public class ExampleRecipeBook {
   private static final RecipeBookRegistry REGISTRY = RecipeBookRegistry.create(ExampleMod.MOD_ID);
}
```

If you are using Forge, you will also need to add `RecipeBookAPIForge.registerRecipeBooks(ExampleMod.MOD_ID, modEventBus)` to your mod constructor for your custom recipe books to load.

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

Recipe Book Types contain the Recipe Type and the categories for the recipe book itself, so you will need one for every Recipe Type you want a custom book for—the categories enum can be reused, however. To create a Recipe Book Type call the `registerType()` on the `REGISTRY` variable we made earlier and pass in a supplier of our Recipe Type and finally the `values()` enum array of our categories enum. If you are using Forge's RegistryObjects you can pass them in directly as they implement Supplier.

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
A Recipe Book Component is the menu box on the screen to the left of the inventory and manages the tabs and ghost recipes. The simplest implementation sets up the ghost recipes and lets vanilla Minecraft do the rest. Start by making a class that extends `RecipeBookComponet` and override `setupGhostRecipe()`. `setupGhostRecipe()` is used to tell the recipe book what ingredient goes to what slot on the menu

Here is an example of how the `setupGhostRecipe()` could be implemented
```java
public class ExampleRecipeBookComponent extends RecipeBookComponet {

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

You can also set the filter button texture sprites and tooltip here. To set the tooltip override `getRecipeFilterName()`. To set the texture sprites override `initFilterButtonTextures()` and call `filterButton.initTextureValues()` like so:
```java
private static final WidgetSprites FILTER_SPRITES = new WidgetSprites(
   new ResourceLocation("recipe_book/example_menu/filter_enabled"),
   new ResourceLocation("recipe_book/example_menu/filter_disabled"),
   new ResourceLocation("recipe_book/example_menu/filter_enabled_highlighted"),
   new ResourceLocation("recipe_book/example_menu/filter_disabled_highlighted"),
);

@Override
protected void initFilterButtonTextuers() {
   filterButton.initTextureValue(FILTER_SPRITES);
}
```

## Container Screens
For container screens that use the default vanilla container screen size (176 x 166), RecipeBook API provides a simple screen implementation called `SimpleRecipeBookScreen` for quickly adding recipe book support to your screens. It also comes with some methods for customizing the recipe book button if your screen has a different style than vanilla Minecraft

**Methods**
- `recipeButtonPos()`
- `recipeButtonSize()`
- `recipeButtonSprites()`

It is not required that you use it, but if you do use `SimpleRecipeBookScreen` then when creating the constructor for your screen class there will be an extra parameter for specifying your Recipe Book Component which you provide a new instance of

## Recipes
When creating a recipe you will need to implement the `CategorizedRecipe` interface for specifying the tab/category that the recipe will appear in as well as making sure `isSpecial()` returns false otherwise the game will not add the recipe to the recipe book. You should also consider implementing the `getGroup` method so that recipes can be grouped together in the recipe book.

## Category Serialization
The final two things we must do when creating a custom recipe book are 1. to add our category enum to the recipe serializer for recipe JSONs to be able to set the category they will be added to. This is done by creating a new constant variable like so:

```java
public enum ExampleRecipeBookCategories implements RecipeBookCategoryEnum {
   EXAMPLE_CATEGORY("example_category", new ItemStack(Items.DIAMOND));

   public static final Codec<ExampleRecipeBookCategories> CODEC = RecipeBookCategoryEnum.codec(ExampleRecipeBookCategories::values);

// ... [other code]
}
```

And adding it to your recipe serializer codec:

```java
@Override
public Codec<ExampleRecipe> codec() {
   return RecordBuilder.create(instance -> instance.group(
      // ... [other serialization code]
      ExampleRecipeBookCategories.CODEC.fieldOf("category").orElse(ExampleRecipeBookCategories.EXAMPLE_CATEGORY).forGetter(recipe -> recipe.category)
   ).apply(instance, ExampleRecipe::new));
}
```

And 2. to add our enum category to the network serializers.

```java
@Override
public ExampleRecipe fromNetwork(FriendlyByteBuf buf) {
   ExampleRecipeCategories category = buf.readEnum(ExampleRecipeCategories.class);
   // ... [other network decoding]
}

@Override
public ExampleRecipe toNetwork(FriendlyByteBuf buf, ExampleRecipe recipe) {
   buf.writeEnum(recipe.getRecipeBookCategory());
   // ... [other network encoding]
}
```

That's it you should now have a fully functioning recipe book for your processing/crafting menu.