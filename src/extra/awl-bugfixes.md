## A race condition that could instantiate the player twice.

[`90454b187`](https://github.com/vonder-games-thailand/2026-AWL/commit/90454b187) — [Update] Guard instantiate player while already instantiating one.

Problem:

`SceneController.InstantiatePlayer()` can be called twice in a row during a main menu  (starting of the game) when player click the Quick menu really fast, resulting in a bug where player don't get register his movement.

Fix:

Guard that in `InstantiatePlayer()` by letting the player finish loading first before loading the next one.

<figure>
<img class="shot" src="/media/awl-bug-1-instantiateplayer.png" alt="Diff inside InstantiatePlayer: the create-player block is now preceded by an await on UniTask.WaitWhile(() => _isPlayerInstantiating), then sets that flag true and wraps the original load-and-instantiate work in a try/finally that clears the flag again." loading="lazy">
</figure>

## Dungeons failing to load when the player warped there.

[`c6e74a40d`](https://github.com/vonder-games-thailand/2026-AWL/commit/c6e74a40d) — [FIX] The dungeon don't load when player warp there.

Problem:

When teleporting to sub level, the sub level don't have problem loading. But when teleport to sub level in the dungeon, the sub level doesn't loaded.

Fix:

The sub level in dungeon use different class than normal other sub level. That's why other sub level work, the dungeon doesn't. The fix is to use the `DungeonManagerNew.SetAreaActive()` at the same place to `SubLevelManager` .

Looking further both class have the exact same shape inside so it would be easy to make them inherit from the same class but I didn't go further.

<figure>
<img class="shot" src="/media/awl-bug-2-dungeonsetareaactive.png" alt="Diff inside SetPlayerToTargetWaypoint: next to the existing SubLevelManager.Instance.SetAreaActive(warp) call, two lines are added doing the same for DungeonManagerNew._instance when it is not null." loading="lazy">
</figure>
