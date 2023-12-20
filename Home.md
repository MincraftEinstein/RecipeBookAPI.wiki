# Welcome to the RecipeBookAPI wiki!

![](https://img.shields.io/badge/Mod%20Loaders-Forge%20%26%20Fabric-green?style=for-the-badge)
[![Curseforge](https://img.shields.io/badge/Curseforge-Page-orange?style=for-the-badge&logo=curseforge "Curseforge")](https://curseforge.com/minecraft/mc-mods/recipebook-api)
[![Modrinth](https://img.shields.io/badge/Modrinth-Page-1bd96a?style=for-the-badge&logo=modrinth "Modrinth")](https://modrinth.com/mod/recipebook-api)
[![Discord Invite](https://img.shields.io/badge/Discord-Einstein%27s%20Lab-blue?style=for-the-badge&logo=discord)](https://discord.gg/gSsaFAvrBM)

Provides a simple to use API to create recipe book support for custom processing/crafting menus.

# Getting Started
Note: This wiki will be using `moj` mappings

In your `build.gradle` file add the following

```groovy
repositories {
   maven {
      url = "https://cursemaven.com"
      content {
         includeGroup "curse.maven"
      }
   }
}

dependencies {
   // Fabric
   modImplemtation("curse.maven:recipebook-api-936996:${recipebook_api_version}")

   // Forge
   implementation fg.deobf("curse.maven:recipebook-api-936996:${recipebook_api_version}")

   // Multiloader common
   implementation "curse.maven:recipebook-api-936996:${recipebook_api_version}"
}
```
For setup information visit [CurseMaven](https://www.cursemaven.com)

Alternatively, you could use [Modrinth's Maven](https://docs.modrinth.com/maven)

In your `gradle.properies` file add `recipebook_api_version=0` and replace the `0` with the ID of a file on CurseForge. For help with getting a file's ID on CurseForge visit [CurseMaven](https://www.cursemaven.com)