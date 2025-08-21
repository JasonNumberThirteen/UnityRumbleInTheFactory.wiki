There are five different types of tiles and each of them represents its own behaviour. The tiles are detailed in the following table:

| Sprite | Type | Description | Is it passable? |
| :---: | :---: | --- | :---: |
| ![Bricks](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/assets/40078536/af8a93f6-aded-48ea-9a89-ecf4b8c6a82a) | Bricks | A destructible obstacle, it can take damage from every side and this may be used for tactics to block enemies. | ❌ |
| ![Metal](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/assets/40078536/6f00dc35-0103-452a-aa67-48ca52e132ef) | Metal | An indestructible obstacle, can be destroyed only by player robots on the highest (**fourth**) rank. | ❌ |
| ![Grid](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/assets/40078536/70bb21bf-0274-4636-902d-8d20168621b9) | Grid | A tile reducing visibility of all entities. | ✅ |
| ![Slippery Floor](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/assets/40078536/c9755ae6-ca05-415d-b2bd-fae1807b11fe) | Slippery Floor | A tile moving player robots forward even when they neither move nor change direction (**affects only the players**). | ✅ |
| ![Toxic Waste](https://github.com/JasonNumberThirteen/UnityRumbleInTheFactory/assets/40078536/73b32677-c974-4cf1-afe0-f43f75cbd6c6) | Toxic Waste | An impassable tile for robots (however **bullets can fly through it!**) | ❌ |

All tile sprites have **8x8 pixels**.