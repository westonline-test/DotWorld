# Dot World

**简体中文** · [English](./README.en.md)

**你的第一颗弹珠，是太阳神阿波罗。**

你是个普通的高中生，打弹珠却准得出奇。一天，一道光把你吸进了弹珠机。再睁眼时，你已经站在了宙斯的王座前。

在这里，世界树枝头的每一颗果实都是一个弹珠世界。宙斯答应你，只要带领神族联军攻入冥界，打败冥王哈迪斯，他就用世界弹射装置送你回家。听起来是笔好买卖，直到你在冰原上遇见第一个讨伐目标。霜巨人开口就问你——

> 你们神族已经侵占那么多国度了，还不愿停手吗？

《Dot World》是一款 2D 像素风弹球游戏。等阿波罗落到挡板尖端，按下**鼠标左键**，让他借墙反弹，一头撞上霜巨人。每撞一次，巨人身上就多一层灼烧。叠满的那一刻，火焰轰然炸开。

到了中庭，雷神托尔的闪电快得让人招架不住。好在冰之魔女尼福尔海姆能让弹幕慢下来，给你留出回击的空当。冥界里，炼金术士莱莎的打法又不一样。人都弹回挡板了，敌人还在中毒掉血。最后一战，你会选谁和你一起出征？

## 实机截图

| 主菜单 · 世界树 | 冰原 · 太阳神阿波罗 |
| :---: | :---: |
| [![世界树的枝头挂着一颗颗弹珠世界，树前是选关和退出按钮](./docs/screenshots/main-menu.png)](./docs/screenshots/main-menu.png) | [![阿波罗在冰原上向指挥官介绍讨伐霜巨人的任务](./docs/screenshots/apollo.png)](./docs/screenshots/apollo.png) |

| 中庭 · 冰之魔女尼福尔海姆 | 冥界 · 炼金术士莱莎 |
| :---: | :---: |
| [![尼福尔海姆在中庭的小镇介绍雷神的试炼](./docs/screenshots/niflheim.png)](./docs/screenshots/niflheim.png) | [![莱莎带着一瓶绿色药剂，在岩浆河旁与指挥官会合](./docs/screenshots/ryza.png)](./docs/screenshots/ryza.png) |

| 第一关 · 霜巨人 | 第二关 · 雷神托尔 |
| :---: | :---: |
| [![霜巨人射出冰锥，阿波罗已在他身上叠了四层灼烧](./docs/screenshots/frost-giant.png)](./docs/screenshots/frost-giant.png) | [![尼福尔海姆飞过木桥，托尔周身覆着冰霜，雷球从侧面掠过](./docs/screenshots/thor.png)](./docs/screenshots/thor.png) |

| 第三关 · 冥王哈迪斯？ | 最终战 · 神主宙斯 |
| :---: | :---: |
| [![莱莎落向挡板，哈迪斯身上仍有两层剧毒](./docs/screenshots/hades.png)](./docs/screenshots/hades.png) | [![宙斯向下发射法球，阿波罗正飞过神庭的石板路](./docs/screenshots/zeus.png)](./docs/screenshots/zeus.png) |

<details>
<summary>在 Unreal Engine 5.7 中运行</summary>

安装 Git LFS 后，执行以下命令获取项目和游戏资源。

```sh
git lfs install
git clone https://github.com/westonline-test/DotWorld.git
cd DotWorld
git lfs pull
```

用 Unreal Engine 5.7 打开 [DotWorld.uproject](./DotWorld.uproject)，在默认地图 `00_Menu` 中点击「播放」，再选择 **Select Level → Level 1**。从主菜单进入关卡会加载对应的角色和头像。通关进度保存在本地。

</details>
