Touge Plugin is a plugin for Assetto Corsa servers that enables touge racing with an elo system and automatic enforcement of touge rules. Designed for competitive head-to-head driving. Find some live example servers running the plugin [here](https://assetto.scratchedclan.nl/servers).

_Note_: This version of the Touge Plugin only works on AssettoServer v0.0.55-pre31.

# Installation
- **Download the plugin**  
    [Click here to download the plugin for AssettoServer v0.0.55-pre31](). You can find an older version of the plugin for versions v0.0.55-pre25 and -pre26 [here](https://github.com/EricManintveld/TougePlugin/wiki/Downloads).
- **Extract it**  
    Place the contents into your server's `plugins` directory.
- **Activate the plugin in `extra_cfg.yaml`
    In `cfg\extra_cfg.yaml` add 'TougePlugin' to the list of `EnablePlugin`.
- **Run your server once**  
    This will generate configuration files inside the `cfg` folder.
- **Customize your ruleset**  
    Set up your courses in the `touge_course_setup.yml` file and adjust the settings in `plugin_touge_cfg.yml` to your liking.

# Configuration

## `touge_course_setup.yml`
The `touge_course_setup.yml` file is used to setup the courses on various maps. You can use [comfy map](https://www.overtake.gg/downloads/comfy-map.52623/) to get the position and heading value. These values are needed for setting up starting points and finish lines. You will find a step-by-step guide on how to get these values [here](https://github.com/EricManintveld/TougePlugin/wiki/How-to-setup-spawn-points-with-Comfymap). The two finish line points represent the left and right point of the finish line. So imagine a line between these two points, this is your finish line. 

The following example contains courses for two tracks, one for Shutoko and one for Gunma. For Shutoko it contains two different courses, while Gunma just contains a single course. Note that it's not required to set a finish line if you want to use the track's built-in finish line and set `UseTrackFinish: true` in `plugin_touge_cfg.yml`. Configurations for different tracks can all be stored in the same file. You can use the configuration below as a starting point. Also, feel free to share your configs in the [Discord](https://discord.gg/z22Pcsy3df).
```
Tracks:
  shuto_revival_project_beta-main_layout:
    Courses:
      C1 Dash:
        FinishLine:
          - [-110.96, 16.55, -9157.65]
          - [-118.57, 16.63, -9161.25]
        StartingSlots:
          - Leader:
              Position: [2986.3,13,-9128.1]
              Heading: -50
            Follower:
              Position: [2982.4,13,-9121.2]
              Heading: -53
      Yaesu Route:
        FinishLine:
          - [1348.07, 15.12, -5881.17]
          - [1336.85, 15.01, -5880.16]
        StartingSlots:
          - Leader:
              Position: [2316.4,13.1,-8107.3]
              Heading: 1
            Follower:
              Position: [2322.7,13.1,-8104]
              Heading: 10
  pk_gunma_cycle_sports_center-gcsc_full_attack:
    Courses:
      Gunsai Loop:
        FinishLine:
          - [-110.96, 16.55, -9157.65]
          - [-118.57, 16.63, -9161.25]
        StartingSlots:
          - Leader:
              Position: [-207.5,467.7,-95.9]
              Heading: -18
            Follower:
              Position: [-201.5,467.4,-89.3]
              Heading: -18
          - Leader:
              Position: [-207.5,467.7,-95.9]
              Heading: -18
            Follower:
              Position: [-201.5,467.4,-89.3]
              Heading: 23
```

__Please note:__ The track name should be `trackname`-`layout`, so: `shuto_revival_project_beta-main_layout`.

## `plugin_touge_cfg.yml`

This next section will explain each configuration option in the `plugin_touge_cfg.yml`. The explanations are grouped by topic.

---

### Elo Configuration

#### `CarPerformanceRatings`
**Type:** `Dictionary<string, int>`  
**Description:** Specifies performance ratings for different car models.  
**Usage:** Each key represents the car's internal model name (e.g., `ks_mazda_miata`) and the value is a performance score between **1** and **1000**.  
**Purpose:** Used in player elo calculations to improve fairness. Winning in a faster car against a slower car will award less elo gain than beating a fast car using a slower one.  
**Example:**
```yaml
CarPerformanceRatings:
  ks_mazda_miata: 125
  ks_toyota_ae86: 131
```

#### `MaxEloGain`
**Type:** `int`  
**Description:** The maximum amount of elo rating a player can gain (or lose) in a single race.  
**Constraints:** Must be a **positive integer**.  
**Purpose:** Gives control over the volatility of the rating system.

#### `ProvisionalRaces`
**Type:** `int`  
**Description:** The number of initial races a player is considered "provisional" in the elo system.  
**Constraints:** Must be **greater than 0**.  
**Purpose:** Allows for slightly larger elo changes than configured in MaxEloGain while a player's skill is still being established.

#### `MaxEloGainProvisional`
**Type:** `int`  
**Description:** The maximum elo gain/loss while a player is still provisional.  
**Constraints:** Must be **greater than 0**.  
**Purpose:** Allows for a faster elo adjustment during provisional matches compared to regular ones.

---

### Race Setup

#### `IsRollingStart`
**Type:** `bool`  
**Description:** Enables or disables rolling starts.  
**Usage:**  
- `true`: Cars start moving at the beginning of the race.  
- `false`: Cars are stationary at the start.

#### `UseTrackFinish`
**Type:** `bool`  
**Description:** Whether to use the track's built-in finish line as the course endpoint.  
**Usage:**  
- `true`: Track finish line is used.  
- `false`: Custom finish defined in `touge_course_setup.yml` is used instead.

#### `RuleSetType`
**Type:** `string`  
**Options:** `BattleStage`, `CatAndMouse`  
**Description:** Defines the ruleset used for touge sessions. Find a more detailed description of the different rulesets [here](https://github.com/EricManintveld/TougePlugin/wiki/Rulesets-Explained).  
**Purpose:** Allows switching between different gameplay styles.  
**Constraints:** Must be one of the specified options.

#### `EnableOutrunRace`
**Type:** `bool`  
**Description:** Whether players are allowed to challenge others to outrun races.  
**Usage:**  
- `true`: Outrun races are available.  
- `false`: Outrun races are disabled.

#### `EnableCourseRace`
**Type:** `bool`  
**Description:** Whether players are allowed to challenge others to defined-finish-line (course) races.  
**Usage:**  
- `true`: Course races are available.  
- `false`: Course races are disabled.

#### `CourseOutrunTime`
**Type:** `int`  
**Description:** The number of seconds the **chase car** has to cross the finish line after the **lead car** finishes.  
**Constraints:** Must be between **1 and 60 seconds, and can contain a decimal point.** So, 1.5 is a valid value.  
**Purpose:** Used to determine if the lead car successfully outran the chase car.

#### `OutrunLeadTimeout`
**Type:** `int`  
**Description:** Time limit in seconds for outrun races. If the leader stays ahead for this duration, they win.  
**Constraints:** Must be **greater than 0**.

#### `OutrunLeadDistance`
**Type:** `int`  
**Description:** Distance in meters the lead car must maintain to win in an outrun race.  
**Constraints:** Must be **greater than 0**.

---

### Database

#### `IsDbLocalMode`
**Type:** `bool`  
**Description:** Whether the system should use a local in-memory or file-based database instead of a PostgreSQL server.  
**Usage:**
- `true`: No external DB needed; local data only.
- `false`: Requires valid PostgreSQL connection string.

#### `PostgresqlConnectionString`
**Type:** `string?`  
**Description:** Connection string used to connect to a PostgreSQL database.  
**Constraints:**  
- Must be non-empty **only if** `isDbLocalMode` is `false`.  
**Purpose:** Provides data persistence and multi-server support in non-local setups.

**Example:**
```yaml
postgresqlConnectionString: "Host={IP/URL};Port={Port};Username={Username};Password={Password};Database={Database name}"
```

---

### HUD

#### `DiscreteMode`
**Type:** `bool`  
**Description:** Toggles discrete mode for the HUD. In discrete mode, the HUD only appears when necessary.  
**Usage:**  
- `true`: HUD is shown contextually.  
- `false`: HUD is always visible.

#### `SteamAPIKey`
**Type:** `string`  
**Description:** Your Steam API key. **Not required**. You can find your Steam API key [here](https://steamcommunity.com/dev/apikey).  
**Constraints:** **Keep this value private**, never share it publicly.  
**Purpose:** Used for for loading player avatars through Steam.

## Discord
If you have any questions, feel free to reach out to me through [Discord](https://discord.gg/z22Pcsy3df).