# Dot World

[简体中文](./README.md) · **English**

**Your first pinball is Apollo, god of the sun.**

You're an ordinary high school student with a knack for making impossible shots at the pinball table. One day, a flash of light pulls you through the glass. When you open your eyes, you're standing before the throne of Zeus.

Every fruit on the World Tree holds a pinball world of its own. Zeus offers you a deal. Lead his army into the Underworld and defeat Hades, and he'll send you home using the launcher that connects the worlds. It sounds fair enough until you reach the ice fields and hear what your first target, the Frost Giant, has to say.

> How many realms have you gods taken already? When will it be enough?

*Dot World* is a 2D pixel art pinball game. Wait for Apollo to reach the tip of a flipper, then **left-click** to bank him off the wall and straight into the Frost Giant. Each hit adds a stack of Burn. Keep the rally going and the whole stack explodes.

In Midgard, Thor's lightning comes at you fast. Niflheim, the ice witch, slows his volleys long enough for you to line up your next shot. Down in the Underworld, Ryza the alchemist has a trick of her own. Her poison keeps eating away at the enemy's health long after she's bounced back to the flippers. When the final battle comes, who will you take with you?

## Gameplay screenshots

| Main menu · The World Tree | Ice fields · Apollo, god of the sun |
| :---: | :---: |
| [![Pinball worlds hang from the World Tree behind the Select Level and Exit buttons](./docs/screenshots/main-menu.png)](./docs/screenshots/main-menu.png) | [![Apollo briefs the commander on the mission to defeat the Frost Giant](./docs/screenshots/apollo.png)](./docs/screenshots/apollo.png) |

| Midgard · Niflheim, the ice witch | Underworld · Ryza, the alchemist |
| :---: | :---: |
| [![Niflheim explains Thor's trial in a town in Midgard](./docs/screenshots/niflheim.png)](./docs/screenshots/niflheim.png) | [![Ryza meets the commander by a river of lava, a green potion in hand](./docs/screenshots/ryza.png)](./docs/screenshots/ryza.png) |

| Level 1 · The Frost Giant | Level 2 · Thor, god of thunder |
| :---: | :---: |
| [![The Frost Giant fires icicles with four stacks of Burn from Apollo](./docs/screenshots/frost-giant.png)](./docs/screenshots/frost-giant.png) | [![Niflheim sails over a wooden bridge as an orb of lightning flies past and frost surrounds Thor](./docs/screenshots/thor.png)](./docs/screenshots/thor.png) |

| Level 3 · Hades? | Final battle · Zeus, king of the gods |
| :---: | :---: |
| [![Ryza drops toward the flippers while two stacks of Poison linger on Hades](./docs/screenshots/hades.png)](./docs/screenshots/hades.png) | [![Zeus fires a glowing orb as Apollo flies over the stone path in the court of the gods](./docs/screenshots/zeus.png)](./docs/screenshots/zeus.png) |

<details>
<summary>Run the project in Unreal Engine 5.7</summary>

Install Git LFS, then run these commands to download the project and its assets.

```sh
git lfs install
git clone https://github.com/westonline-test/DotWorld.git
cd DotWorld
git lfs pull
```

Open [DotWorld.uproject](./DotWorld.uproject) in Unreal Engine 5.7. Press **Play** on the default map, `00_Menu`, then choose **Select Level → Level 1**. Starting from the menu loads the hero and portrait for each level. The game saves your progress locally.

</details>
