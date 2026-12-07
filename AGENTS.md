# Nookure Inventory — Paper GUI Development Guide for AI Agents

This document explains how to build declarative, template-driven Minecraft inventories for Paper (and Spigot with Adventure) plugins using **`nookure-inventory`**. Follow these patterns strictly to ensure valid XML/Pebble templates, async rendering, clean action handling, and proper i18n integration.

---

## 1. Project Setup (Gradle Kotlin DSL)

Always use **Gradle (Kotlin DSL)** with centralized dependency management via **`gradle/libs.versions.toml`**.

### Version Catalog (`gradle/libs.versions.toml`)

```toml
[versions]
paper = "1.21.4-R0.1-SNAPSHOT"
nookureInventory = "1.1.1"
shadowJar = "9.4.1"

[libraries]
paperApi = { group = "io.papermc.paper", name = "paper-api", version.ref = "paper" }
nookureInventory = { group = "com.nookure.inventory", name = "api", version.ref = "nookureInventory" }

[plugins]
shadowJar = { id = "com.gradleup.shadow", version.ref = "shadowJar" }
```

### Repositories & Dependencies (`build.gradle.kts`)

`nookure-inventory` is published to the Nookure Reposilite repository under `com.nookure.inventory:api` and targets **Java 17+**. It brings Pebble (`io.pebbletemplates:pebble`), Jakarta XML Bind (`jakarta.xml.bind`), and JAXB runtime (`org.glassfish.jaxb:jaxb-runtime`) transitively.

```kotlin
repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.nookure.com/releases")
    // maven("https://repo.nookure.com/snapshots") // if using -SNAPSHOT versions
}

dependencies {
    compileOnly(libs.paperApi)
    implementation(libs.nookureInventory)
}

tasks.shadowJar {
    // Required so JAXB and Pebble service providers resolve inside the shaded jar
    mergeServiceFiles()
    filesMatching("META-INF/services/**") {
        duplicatesStrategy = DuplicatesStrategy.INCLUDE
    }
}
```

> **Spigot note:** Paper 1.16.5+ includes Adventure and MiniMessage natively. On plain Spigot, you must bundle Adventure and MiniMessage yourself.

---

## 2. Engine Initialization (`PaperNookureInventoryEngine`)

**Always** construct `PaperNookureInventoryEngine` via `PaperNookureInventoryEngine.Builder` rather than calling the raw constructor directly.

The builder automatically:
1. Configures a Pebble `FileLoader` pointing to `<pluginDataFolder>/<templateFolder>` (defaults to `"gui"`).
2. Defaults `I18nAdapter<Player>` to `DefaultPaperAdapter` (MiniMessage parser) if none is provided.
3. Registers all four built-in Pebble extensions: `PaginationItemExtension`, `OpenInventoryExtension`, `GetBukkitPlayerExtension`, and `TranslateExtension`.
4. Registers `InventoryListener` with Bukkit's `PluginManager` (handles click cancellation, top-inventory drag cancellation, and `InventoryCloseEvent` / `PlayerQuitEvent` cleanup).
5. Registers `CustomActionRegistry` in `Bukkit.getServicesManager()` (if not already registered).

```java
package com.example.myplugin;

import com.nookure.core.inv.paper.PaperNookureInventoryEngine;
import com.nookure.core.inv.paper.service.CustomActionRegistry;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {
    private PaperNookureInventoryEngine inventoryEngine;

    @Override
    public void onEnable() {
        // Templates are loaded from the plugin's data folder on disk, NOT the classpath.
        // Always extract bundled default templates before opening them.
        saveResource("gui/main-menu.peb", false);
        saveResource("gui/components/pagination.peb", false);

        this.inventoryEngine = new PaperNookureInventoryEngine.Builder()
                .plugin(this)
                .templateFolder("gui")                  // optional, defaults to "gui"
                .i18nAdapter(new MyI18nAdapter())       // optional, defaults to DefaultPaperAdapter
                .extensions(new MyPebbleExtension())    // optional extra Pebble extensions
                .build();

        // Register custom actions AFTER building the engine so CustomActionRegistry is registered
        CustomActionRegistry actionRegistry = Bukkit.getServicesManager().load(CustomActionRegistry.class);
        if (actionRegistry != null) {
            actionRegistry.registerAction(new GiveRewardAction());
        }
    }
}
```

### Opening Inventories (`openAsync`)

Always open inventories using `engine.openAsync(player, templateName, keyValueArgs...)`:

```java
// Simple static or player-aware layout ("player" is injected automatically)
inventoryEngine.openAsync(player, "main-menu.peb");

// Passing template context as key-value pairs (keys must be String)
inventoryEngine.openAsync(
        player,
        "shop.peb",
        "items", shopItems,
        "balance", playerBalance,
        "page", 1
);
```

**Execution flow of `openAsync`:**
1. Converts varargs into a `Map<String, Object>` and puts `"player"` if not already present.
2. Evaluates the Pebble template and unmarshals XML into `GuiLayout` **asynchronously**.
3. Switches back to the **main Bukkit thread**, verifies `player.isOnline()`, checks `<permission>` (sending `<noPermissionMessage>` if denied), constructs `InventoryContainer`, registers it in `PaperOpenInventoryRegistry`, and opens the inventory.

---

## 3. XML Layout Specification (`<GuiLayout>`)

Every inventory template must render into a valid XML document with `<GuiLayout>` as the root element. Use `.peb` for dynamic Pebble templates and `.xml` for static layouts.

You may optionally include the XML header and `DOCTYPE` for IDE autocompletion (external DTD fetching is disabled at runtime in `SAXParserFactory` for XXE safety):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE GuiLayout SYSTEM "https://nookure.com/xsd/inv/v1/GuiLayout.xsd">
{# @pebvariable name="player" type="org.bukkit.entity.Player" #}
<GuiLayout>
    <Head>
        <title>[#FF6545]Main Menu</title>
        <rows>3</rows>
        <permission>myplugin.menu.open</permission>
        <noPermissionMessage><![CDATA[<red>You cannot open this menu!]]></noPermissionMessage>
    </Head>
    <Items>
        <Item slot="13" material="DIAMOND" amount="1" enchanted="true">
            <Name>[aqua][bold]Welcome, {{ player.name }}![/bold][/aqua]</Name>
            <Lore>
                <LoreLine>[gray]Click to run an action.[/gray]</LoreLine>
                <LoreLine>[yellow]Literal brackets: \[VIP\][/yellow]</LoreLine>
            </Lore>
            <Actions>
                <Action type="SEND_MESSAGE" value="[green]Hello {{ player.name }}!"/>
                <Action type="CLOSE_INVENTORY"/>
            </Actions>
        </Item>
    </Items>
</GuiLayout>
```

### `<Head>` Elements

| Element | Required | Description |
| --- | --- | --- |
| `<title tl="false">` | Recommended | Inventory title. Uses `[tag]` MiniMessage syntax. Set `tl="true"` to pass the text as an i18n key to `I18nAdapter`. |
| `<rows>` | **Yes** | Integer from **`1` to `6`**. Determines inventory size (`rows * 9`, slots `0` to `rows * 9 - 1`). |
| `<permission>` | No | Bukkit permission node checked before opening the inventory. |
| `<noPermissionMessage>` | No | Message sent if permission check fails. Defaults to `<red>You do not have permission to open this inventory`. **Note:** Not processed by `MiniMessageAdapter`, so wrap `<tag>` MiniMessage syntax in `<![CDATA[...]]>` (or escape `&lt;`/`&gt;`). |

### MiniMessage Formatting in XML (`MiniMessageAdapter`)

Because `<` and `>` conflict with XML tags, `MiniMessageAdapter` automatically converts `[` → `<` and `]` → `>` on:
- `<title>`
- `<Name>`
- `<LoreLine>`
- `<LiteralLore>`
- `SEND_MESSAGE` action `value`

Rules:
- Use `[red]Text[/red]`, `[#F5A9C1]Hex[/#F5A9C1]`, `[gradient:red:blue]Gradient[/gradient]`, etc.
- To output literal square brackets, escape them with a backslash: `\[VIP\]`.
- Leading/trailing whitespace and outer blank lines are automatically trimmed.
- On Paper, `<Name>` and lore lines automatically disable Minecraft's default italic decoration (`TextDecoration.ITALIC = FALSE`) unless explicitly styled.

---

## 4. Items (`<Item>`)

Place `<Item>` elements inside `<Items>`.

### `<Item>` Attributes

| Attribute | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `slot` | `int` | **Yes** | — | 0-indexed slot (`0` to `rows * 9 - 1`). Out-of-bounds throws `UserFriendlyRuntimeException`. |
| `material` | `String` | Conditional | — | Bukkit `Material` enum name (case-insensitive). Required unless `head` is set. |
| `head` | `String` | Conditional | — | Player head value. Used when `material` is omitted. |
| `headType` | `HeadType` | If `head` is set | — | One of `PLAYER`, `PLAYER_UUID`, `URL`, `BASE64`. |
| `id` | `String` | No | `<material\|HEAD>$<slot>` | Unique item ID stored in PDC (`nookureinventory:item_id`) to bind click actions. |
| `amount` | `int` | No | `1` | Stack size clamped to `1..64`. |
| `enchanted` | `boolean` | No | `false` | Adds a hidden enchantment glint (`ItemFlag.HIDE_ENCHANTS`). |
| `tl` | `boolean` | No | `false` | When `true`, passes `<Name>`, `<Lore>`, and `<LiteralLore>` to `I18nAdapter` with `isKey = true`. |

> **Important:** Every `<Item>` with `<Actions>` is looked up by its `id` on click. If you specify an explicit `id`, ensure it is **unique across the entire inventory** (especially inside `{% for %}` loops), or omit `id` to let the engine generate a slot-unique ID automatically.

### Player Heads (`head` & `headType`)

Omit `material` and provide both `head` and `headType`:

```xml
<!-- By online/offline player UUID (recommended) -->
<Item slot="10" headType="PLAYER_UUID" head="{{ target.uniqueId }}">
    <Name>[gold]{{ target.name }}[/gold]</Name>
</Item>

<!-- By player username -->
<Item slot="11" headType="PLAYER" head="Notch">
    <Name>[gold]Notch[/gold]</Name>
</Item>

<!-- By Mojang texture URL or Base64 texture value -->
<Item slot="12" headType="URL" head="http://textures.minecraft.net/texture/...">
    <Name>[aqua]Custom Texture[/aqua]</Name>
</Item>
<Item slot="13" headType="BASE64" head="eyJ0ZXh0dXJlcyI6...">
    <Name>[aqua]Base64 Skull[/aqua]</Name>
</Item>
```

### Lore (`<Lore>` vs `<LiteralLore>`)

- **`<Lore>`**: Explicit lines using `<LoreLine>` elements (best for dynamic loops/conditionals and i18n keys):
  ```xml
  <Lore>
      <LoreLine>[gray]Price: [gold]$100[/gold]</LoreLine>
      <LoreLine>[green]Click to purchase[/green]</LoreLine>
  </Lore>
  ```
- **`<LiteralLore>`**: Plain multiline text block split by `\n` and trimmed per line (concise for static descriptions):
  ```xml
  <LiteralLore>
      [gray]Price: [gold]$100[/gold]
      [green]Click to purchase[/green]
  </LiteralLore>
  ```
- If both `<Lore>` and `<LiteralLore>` are present on the same `<Item>`, `<LiteralLore>` lines are appended after `<Lore>`.

---

## 5. Actions (`<Actions>` & `ActionType`)

An `<Item>` can declare multiple `<Action>` elements inside `<Actions>`. They execute sequentially on the main thread when the player clicks the item. All clicks inside the GUI are automatically cancelled (`event.setCancelled(true)`).

### Built-in Actions

| `type` | `value` | Behavior |
| --- | --- | --- |
| `CLOSE_INVENTORY` | Not used | Closes the player's current inventory. |
| `SEND_MESSAGE` | **Required** | Sends a MiniMessage message (`[tag]` syntax supported) via `I18nAdapter`. |
| `RUN_COMMAND_AS_PLAYER` | **Required** | Runs the command as the clicking player (leading `/` is stripped automatically). |
| `RUN_COMMAND_AS_CONSOLE` | **Required** | Dispatches the command as console (leading `/` is stripped automatically). |
| `OPEN_INVENTORY` | **Required** (JSON) | Closes the current inventory and calls `openAsync` for another layout. Always generate `value` via `inventoryProps(...)`. |
| `NEXT_PAGE` | Not used | Re-opens the current layout with `page + 1`. Requires `"page"` in the inventory context. |
| `PREVIOUS_PAGE` | Not used | Re-opens the current layout with `page - 1`. Requires `"page"` in the inventory context. |

### Opening Another Inventory (`OPEN_INVENTORY` + `inventoryProps`)

**Always** use the `inventoryProps(name, contextMap)` Pebble function instead of hand-writing JSON inside XML attributes:

```xml
<!-- Without extra context -->
<Action type="OPEN_INVENTORY" value="{{ inventoryProps("settings.peb") }}"/>

<!-- Passing primitive context values (String, Number, Boolean, null) -->
<Action type="OPEN_INVENTORY" value="{{ inventoryProps("player-details.peb", {"targetUuid": target.uniqueId.toString(), "page": 1}) }}"/>
```

> **Important:** `OpenInventoryProps` serializes context values as JSON primitives (`String`, `Number`, `Boolean`, `null`; other objects fall back to `.toString()`). Pass UUIDs or IDs as strings and resolve live Bukkit objects in the target template using `getBukkitPlayer(...)` or a custom Pebble extension.

---

## 6. Custom Actions (`CustomPaperAction`)

For plugin-specific click logic (buying items, toggling settings, mutating state), create a `CustomPaperAction`:

1. Annotate the class with `@CustomActionData(value = "ActionKey", hasValue = true|false)`.
   - Use a unique `UpperCamelCase` key (prefix with your plugin name if collisions are possible, since `CustomActionRegistry` is shared via Bukkit's `ServicesManager`).
   - Set `hasValue = true` to enforce that `<Action value="..."/>` is provided in XML.
2. Extend `CustomPaperAction` and implement `execute(Player player, @Nullable String value)`.
3. Register an instance in `CustomActionRegistry` **after** `PaperNookureInventoryEngine` is built.

```java
package com.example.myplugin.action;

import com.nookure.core.inv.paper.CustomPaperAction;
import com.nookure.core.inv.paper.annotation.CustomActionData;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.Nullable;

@CustomActionData(value = "MyPluginBuyItem", hasValue = true)
public class BuyItemAction extends CustomPaperAction {
    private final ShopService shopService;

    public BuyItemAction(ShopService shopService) {
        this.shopService = shopService;
    }

    @Override
    public void execute(Player player, @Nullable String value) {
        // Runs on the main Bukkit thread inside InventoryClickEvent
        shopService.purchase(player, value);
    }
}
```

Use it in any XML/Pebble template:

```xml
<Actions>
    <Action type="MyPluginBuyItem" value="{{ item.id }}"/>
    <Action type="CLOSE_INVENTORY"/>
</Actions>
```

---

## 7. Pebble Templates, Extensions & Components

Templates are rendered with **Pebble** before XML parsing, allowing loops, conditionals, macros, and template imports.

### Built-in Pebble Functions

Registered automatically when using `PaperNookureInventoryEngine.Builder`:

| Function | Signature | Returns | Description |
| --- | --- | --- | --- |
| `pagination` | `pagination(rows, columns, page, total)` | `PaginationData` | Computes `start`, `end`, `lastPage`, `isEmpty` for 1-based `page`. |
| `inventoryProps` | `inventoryProps(name[, context])` | `OpenInventoryProps` | Serializes to JSON for `OPEN_INVENTORY` action `value`. |
| `getBukkitPlayer` | `getBukkitPlayer(value)` | `Player` (or `null`) | Resolves an online `Player` from a `UUID`, UUID string, or player name. |
| `tl` | `tl(key[, player])` | `String` | Translates `key` via `I18nAdapter.translate(key, true, player)`. Uses context `player` if omitted. |

### IDE Variable Hints

Always declare expected context variables at the top of `.peb` templates for clarity and IDE support:

```twig
{# @pebvariable name="player" type="org.bukkit.entity.Player" #}
{# @pebvariable name="page" type="java.lang.Integer" #}
{# @pebvariable name="items" type="java.util.List" #}
```

### Reusable Components (Pebble Macros)

Extract repeated UI elements (borders, navigation footers, close buttons) into shared `.peb` files and import them with `{% import "..." %}`:

```xml
{# gui/components/pagination.peb #}
{% macro paginationFooter(previousSlot=48, nextSlot=50, page=1, pag) %}
{% set canPrevious = page > 1 %}
{% set canNext = page < pag.lastPage %}
    <Item slot="{{ previousSlot }}" material="{% if canPrevious %}ARROW{% else %}BARRIER{% endif %}">
        <Name>{% if canPrevious %}[green]Previous Page[/green]{% else %}[red]No Previous Page[/red]{% endif %}</Name>
        {% if canPrevious %}
        <Actions>
            <Action type="PREVIOUS_PAGE"/>
        </Actions>
        {% endif %}
    </Item>
    <Item slot="{{ nextSlot }}" material="{% if canNext %}ARROW{% else %}BARRIER{% endif %}">
        <Name>{% if canNext %}[green]Next Page[/green]{% else %}[red]No Next Page[/red]{% endif %}</Name>
        {% if canNext %}
        <Actions>
            <Action type="NEXT_PAGE"/>
        </Actions>
        {% endif %}
    </Item>
{% endmacro %}
```

### Custom Pebble Extensions

To expose domain helpers or formatting functions to templates, extend `io.pebbletemplates.pebble.extension.AbstractExtension` and pass it to `.extensions(...)` on `PaperNookureInventoryEngine.Builder`:

```java
public class FormatCurrencyExtension extends AbstractExtension implements Function {
    @Override
    public Map<String, Function> getFunctions() {
        return Map.of("formatCoins", this);
    }

    @Override
    public List<String> getArgumentNames() {
        return List.of("amount");
    }

    @Override
    public Object execute(Map<String, Object> args, PebbleTemplate self, EvaluationContext context, int lineNumber) {
        Number amount = (Number) args.get("amount");
        return amount == null ? "0" : String.format("%,d", amount.longValue());
    }
}
```

---

## 8. Pagination Pattern

Pagination requires two things:
1. Passing `"page", 1` (1-based `int`) in `engine.openAsync(...)` so `GuiMetadata` detects pagination and enables `NEXT_PAGE` / `PREVIOUS_PAGE`.
2. Calling `pagination(rows, columns, page, list.size)` in the template and **always guarding the loop with `{% if not pag.isEmpty %}`**.

```java
// Java side
inventoryEngine.openAsync(
        player,
        "player-list.peb",
        "players", new ArrayList<>(Bukkit.getOnlinePlayers()),
        "page", 1
);
```

```xml
{# gui/player-list.peb #}
{# @pebvariable name="page" type="java.lang.Integer" #}
{# @pebvariable name="players" type="java.util.List" #}
{% import "components/pagination.peb" %}
<GuiLayout>
    <Head>
        <title>[#F5A9C1]Online Players[/#F5A9C1] [gray]- Page {{ page }}[/gray]</title>
        <rows>6</rows>
    </Head>
    <Items>
        {# 9 columns x 5 rows = 45 items per page (slots 0..44); row 6 (45..53) is the footer #}
        {% set pag = pagination(9, 5, page, players.size) %}
        {% if not pag.isEmpty %}
            {% for i in range(pag.start, pag.end, 1) %}
                {% set target = players[i] %}
                {% set slot = i - pag.start %}
                <Item slot="{{ slot }}" headType="PLAYER_UUID" head="{{ target.uniqueId }}">
                    <Name>[aqua]{{ target.name }}[/aqua]</Name>
                    <Lore>
                        <LoreLine>[gray]Click to inspect[/gray]</LoreLine>
                    </Lore>
                    <Actions>
                        <Action type="OPEN_INVENTORY" value="{{ inventoryProps("player-details.peb", {"targetUuid": target.uniqueId.toString()}) }}"/>
                    </Actions>
                </Item>
            {% endfor %}
        {% endif %}
        {{ paginationFooter(48, 50, page, pag) }}
    </Items>
</GuiLayout>
```

> **Important:**
> - `pag.start` and `pag.end` are **inclusive** 0-based indices intended for Pebble's `range(pag.start, pag.end, 1)`.
> - When `total == 0` or `page` exceeds `lastPage`, `pag.isEmpty` is `true` and `end = -1`. Always check `{% if not pag.isEmpty %}` before looping.
> - `NEXT_PAGE` and `PREVIOUS_PAGE` automatically preserve all other context arguments originally passed to `openAsync` and only update `"page"`.

---

## 9. Internationalization (`I18nAdapter<Player>`)

By default, `DefaultPaperAdapter` deserializes strings with MiniMessage directly (ignoring `isKey`). To integrate your plugin's language system (e.g., `nookure-core`'s `MessageContainer` or custom YAML bundles), extend `I18nAdapter<Player>`:

```java
package com.example.myplugin.gui;

import com.nookure.core.inv.I18nAdapter;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.minimessage.MiniMessage;
import net.kyori.adventure.text.serializer.legacy.LegacyComponentSerializer;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.Nullable;

public class PluginI18nAdapter extends I18nAdapter<Player> {
    private final TranslationService translations;

    public PluginI18nAdapter(TranslationService translations) {
        this.translations = translations;
    }

    @Override
    public String translate(String key, boolean isKey, @Nullable Player player) {
        return LegacyComponentSerializer.legacySection().serialize(translateComponent(key, isKey, player));
    }

    @Override
    public Component translateComponent(String key, boolean isKey, @Nullable Player player) {
        String resolved = isKey ? translations.resolve(key, player) : key;
        return MiniMessage.miniMessage().deserialize(resolved);
    }
}
```

Two ways to translate inside templates:
1. **Element-level `tl="true"`**: Set `tl="true"` on `<title tl="true">gui.main.title</title>` or `<Item slot="0" material="STONE" tl="true">` so `<Name>` and lore lines are passed to `I18nAdapter` with `isKey = true`.
2. **Inline Pebble `tl()` function**: `{{ tl("gui.main.title") }}` or `{{ tl("gui.main.title", player) }}` — calls `I18nAdapter.translate(key, true, player)` during template rendering.

---

## 10. Checklist & Common Pitfalls

- **Always** build `PaperNookureInventoryEngine` using `PaperNookureInventoryEngine.Builder` so built-in Pebble extensions, listeners, and `CustomActionRegistry` are registered automatically.
- **Always** extract default templates to `<pluginDataFolder>/<templateFolder>` (e.g., via `saveResource(...)`) — `PaperNookureInventoryEngine` loads templates from disk via `FileLoader`, not from the jar classpath.
- **Always** use `[tag]...[/tag]` instead of `<tag>...</tag>` for MiniMessage inside `<title>`, `<Name>`, `<LoreLine>`, `<LiteralLore>`, and `SEND_MESSAGE` values; escape literal brackets with `\[` and `\]`.
- **Always** wrap `<noPermissionMessage>` in `<![CDATA[...]]>` when using MiniMessage `<tags>`, since it is not passed through `MiniMessageAdapter`.
- **Always** use `inventoryProps(name, context)` for `OPEN_INVENTORY` action values instead of writing raw JSON in XML attributes.
- **Always** guard paginated loops with `{% if not pag.isEmpty %}` and pass `"page"` (1-based) to `openAsync` when using `NEXT_PAGE` / `PREVIOUS_PAGE`.
- **Always** register `CustomPaperAction` instances **after** constructing `PaperNookureInventoryEngine`, and use unique `UpperCamelCase` names in `@CustomActionData`.
- **Never** reuse the same explicit `id` attribute across multiple `<Item>` elements in the same inventory (it overwrites click-action mappings); omit `id` unless needed.
- **Never** set `<rows>` outside `1..6` or `<Item slot="...">` outside `0..(rows * 9 - 1)`.
- **Never** set both `material` and `head` expecting a player head — `PaperItemConverter` only creates a head when `material` is omitted, and requires `headType` to be set.
- **Never** forget `mergeServiceFiles()` together with `filesMatching("META-INF/services/**") { duplicatesStrategy = DuplicatesStrategy.INCLUDE }` in `shadowJar` when shading `nookure-inventory`, or JAXB/Pebble service discovery may fail at runtime.
- **Reference implementation:** See `NookureInventory-Test/` in this repository for working examples of static layouts, pagination, player heads, macros, and `OPEN_INVENTORY`.
