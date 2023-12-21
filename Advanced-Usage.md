# Custom Recipe Context Menu Options
When you right-click a group of recipes a menu will pop up displaying all the recipes in that group. The buttons on this menu can be customized to change the background sprites and ingredient placements by creating a new class and implementing `RecipeContextMenuOption`

Here is an example of what this could look like
```java
public class ExampleRecipeContextOption extends RecipeContextMenuOption {

    @Override
    public WidgetSprites getSprites() {
        return CRAFTING_ITEM_SPRITES;
    }

    @Override
    public List<Pos> calculateIngredientsPositions(RecipeHolder<?> recipeHolder) {
        List<Pos> positions = new ArrayList<>();
        Ingredient ingredient = recipeHolder.value().getIngredients().get(0);
        Ingredient ingredient1 = recipeHolder.value().getIngredients().get(1);

        positions.add(new Pos(10, 5, ingredient));
        positions.add(new Pos(10, 15, ingredient1));
        return positions;
    }
}
```

| Methods                                                     | Comments |
| ----------------------------------------------------------- | -------- |
| getSprites                                                  | Returns a `WigetSprites` for the background of the context menu option. If you want to use vanilla textures `RecipeContextMenuOption` has constant variables for that |
| calculateIngredientsPositions(RecipeHolder<?> recipeHolder) | Returns a list of `Pos` that contain the ingredients and their positions relative to the parent button placement |

One thing to note about this feature though, is that as of right now if [Better Recipe Books](https://curseforge.com/minecraft/mc-mods/brb) is installed the background texture will not work and instead default back to the crafting recipe background