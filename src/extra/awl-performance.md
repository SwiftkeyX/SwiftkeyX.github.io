## How did I test?

### 1. Capture the memory snapshot

I start play mode at the first level and capture the first memory snapshot. Then using cheat tool to teleport to each level. Lastly, teleport back to the initial spot and capture second snapshot.

Compare both snapshot: if memory goes back to roughly where it started after the test, nothing is leaking. Else something is being loaded and never freed.

### 2. Find the problem texture

The heaviest is always the texture. Looking at each texture by eyes from the heaviest first, if some of the texture have a weird name.

- For example, the texture's name have **other level name in it** then I can assume that the one is leaking.
- Another example, I just look directly what the texture look like. If I don't recognize it was in the current level, then this one is also leaking.

### 3. Chaining from that texture to the problem script

Using the reference panel to chaining from that texture to the possible script. Reading each script to understand which is the one leaking.

## What was leaking?

### 1. Level prefabs were loaded and never released

`ea1085829` — [ADD] improve performance by using Release of Addressable. And free unuse asset.

Problem:

Loading a level through Addressables but when the level was destroyed, the level was never release.

Fix:

Keep handle of the Addressables, and release it when the level is destroyed. Beside, that I also use `UnityEngine.Resources.UnloadUnusedAssets()` to free the memory in editor too because `Release()` doesn't free the memory in editor.

<figure>
<img class="shot" src="/media/awl-leak-1-loadlevelprefab.png" alt="Diff adding a LoadLevelPrefab method that loads the prefab through Addressables and returns the AsyncOperationHandle, instead of returning only the prefab and discarding the handle." loading="lazy">
</figure>

<figure>
<img class="shot" src="/media/awl-leak-1-releaselevelassets.png" alt="Diff inside DestroyLevel: it now awaits a new ReleaseLevelAssets method, which waits one frame after Destroy, releases the stored handle, and then awaits Resources.UnloadUnusedAssets." loading="lazy">
</figure>

### 2. A `static` instance survived destroyed

`3f3ed980b` — [ADD] free static instance when destroy. To free prefab memory.

Problem:

In a prefab name `WizardFarmLevel`, it have a `MonoBehaviour` `BuildingManager` which is `static`. So this problem happen:

- `WizardFarmLevel` was loaded, `BuildingManager` was born.
- `WizardFarmLevel` was destroyed, `BuildingManager` survive because it was `static` and nothing free it.

It was a big deal because `BuildingManager` is the farm player manage so it contain massive texture that weight like 1GB of memory when free.

Additionally, I don't think it should be that heavy, so I guess the `BuildingManager` have to do direct reference to all texture include the one it didn't use. That's why it carry all of them into memory.

Fix:

just free it when the prefab is destroy via `OnDestroy()` . There's other problem

<figure>
<img class="shot" src="/media/awl-leak-2-ondestroy.png" alt="Diff adding an OnDestroy to BuildingManager that sets the static Instance back to null, guarded by a check that this is the instance currently registered." loading="lazy">
</figure>

### 3. The whole player atlas was resident at all times

`a136a606f` — [ADD] Download Spine on-demand-loading and Spine addressables packages.\
`0845a31aa` — [ADD] add new Addressable group.\
`96e13a91e` — [ADD] Set Main_Character_Atlas to on-demand loading. Creating its addressable loader.

Problem:

The last one wasn't a leak — it was over-loading. The player character's Spine atlas is split across many texture pages, and all of them were loaded whenever the player existed, even though only a few are needed for any given set of animations.

Fix:

- Added Spine's on-demand loading and Spine Addressables packages, so atlas pages load per page instead of all at once.
- Generated a **low-resolution placeholder** for each page, so a page that hasn't loaded yet draws something blurry instead of nothing.
- Put the atlas textures in their own Addressables group (`SpinePlayerTexture`) so they can be loaded and released independently.
