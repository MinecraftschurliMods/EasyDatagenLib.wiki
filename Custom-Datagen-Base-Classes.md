In order to add your own custom data generators, you can either extend `AbstractDataProvider` or `AbstractRecipeProvider`, depending on your usecase. The way they work is largely the same. Since this is better shown with an example, let's just say you're adding abilities. In any place you see a variation of the word "ability", you can use the thing you're actually datagenning instead.

Our generator consists of two classes: the provider and the builder. The builder is used to build single ability instances, while the provider gets all the ability instances added, and in the end writes them to disk.

# The builder

Let's start with the builder, because that is generally the easier part:
```java
public class AbilityBuilder extends AbstractDataProvider<AbilityBuilder> {
    public AbilityBuilder(ResourceLocation id) {
        super(id);
    }

    @Override
    protected void toJson(JsonObject json) {
        
    }
}
```
The `toJson` method is where the magic happens. In here, everything needed is serialized onto the provided `JsonObject`. To get the values needed in `toJson`, you must add helper methods. For example, if our abilities need an `Ingredient` to activate and an optional advancement completed, the code would look something like this:
```java
public class AbilityBuilder extends AbstractDataProvider<AbilityBuilder> {
    private final Ingredient ingredient;
    private ResourceLocation advancement;

    public AbilityBuilder(ResourceLocation id, Ingredient ingredient) {
        super(id, ingredient);
    }

    public AbilityBuilder setAdvancement(ResourceLocation advancement) {
        this.advancement = advancement;
        return this;
    }

    @Override
    protected void toJson(JsonObject json) {
        json.add("ingredient", ingredient.toJson());
        if (advancement != null) {
            json.addProperty("advancement", advancement.toString());
        }
    }
}
```
Generally, it is preferred to include required properties in the constructor, and have optional properties be handled in separate methods.

# The provider

Our provider is comparably simple:
```java
public abstract class AbilityProvider extends AbstractDataProvider<AbilityBuilder> {
    public AbilityProvider(String namespace, DataGenerator generator) {
        super("ability", namespace, generator);
    }

    @Override
    public String getName() {
        return "Abilities[" + namespace + "]";
    }

    public AbilityBuilder(ResourceLocation id, Ingredient ingredient)
}
```
It is generally recommended to include at least one `builder()` method in the provider that returns a new builder. The provider can then be extended, like so:
```java
public class MyAbilityProvider extends AbilityProvider {
    public MyAbilityProvider(DataGenerator generator) {
        super("mymodid", generator);
    }

    @Override
    public void generate() {
        //add things to generate here
    }
}
```
And that mod-specific provider can then be added in the `GatherDataEvent` like any other provider.

# PotentiallyAbsentItemStack

As you might have noticed, using `Ingredient` or `Item` doesn't work when using items that are not in any loaded mod. For example, if you wanted to use Create's experience nuggets in a recipe, how are you supposed to get it? `PotentiallyAbsentItemStack` solves exactly that problem. Using it instead of `Item`s (especially when handling results and the like) effectively fakes an `ItemStack` to the generator, allowing the use of unknown item ids when generating.

There is also `PotentiallyAbsentFluidStack`, which similarly fakes a `FluidStack` to the generator where needed.

# AbstractDataProvider vs. AbstractRecipeProvider

You might remember the very beginning of this page, where `AbstractRecipeProvider` was mentioned. `AbstractRecipeProvider` is a subclass of `AbstractDataProvider` that is intended to be used for (you guessed it) recipes. Similarly, `AbstractRecipeBuilder` is a subclass of `AbstractDataBuilder` with additional functionality for recipes. The differences are as follows:

- `AbstractRecipeProvider` always outputs into the `data/<namespace>/recipes` folder, whereas `AbstractDataProvider` outputs directly into the `data/<namespace>` folder.
- `AbstractRecipeProvider` automatically adds the recipe type as a property to the recipe JSON.
- `AbstractRecipeBuilder` has support for recipe conditions. Add a condition using `addCondition()`. A `forge:mod_loaded` condition for the mod the recipe type is from is automatically added.