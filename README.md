# workgene — Gene Expansion 02B 本体外观原贴图参考

> 本仓库仅用于临时存放并分类展示 **20 张 GeneCore 本体外观基因原始贴图**，供 ChatGPT 按 `02B_重置本体外观基因_ChatGPT提示词.md` 重绘对照使用。
> 所有贴图均为 **64×64 RGBA 透明 PNG**；重绘时必须保留原图 UV 布局、透明区域与有效像素位置。

## 分类目录与标注

### `01_universal_aura/` — 通用光环（1 张）

| 文件 | 用途 | 使用它的本体基因 |
|---|---|---|
| `gene_aura.png` | 全模型通用发光/染色遮罩（本体用不同 ARGB 染色共用，重绘为中性灰白遮罩） | 所有本体外观基因共用 |

### `02_body_coat/` — 羽毛 / 皮肤 / 甲壳 / 霜 / 透光（6 张）

| 文件 | 用途 | 使用它的本体基因 |
|---|---|---|
| `gene_feather.png` | 立体羽毛配件 | `genecore:chicken_feather`（绒羽） |
| `feather_overlay.png` | 全身羽纹覆盖层 | `genecore:chicken_feather`（绒羽） |
| `gene_hide.png` | 韧皮皮肤覆盖层 | `genecore:cow_hide`（韧皮） |
| `gene_thorn.png` | 荆棘/毒刺底纹（共享） | `genecore:thorn_armor`（荆棘甲壳）、`genecore:toxic_spines`（毒刺） |
| `gene_frost.png` | 霜晶覆盖层 | `genecore:frost_adaptation`（霜寒适应） |
| `gene_translucent.png` | 半透明皮层覆盖层 | `genecore:translucent_skin`（透光皮层） |

### `03_crystal_armor_hard/` — 晶体 / 装甲 / 骨刺 / 毒牙（4 张）

| 文件 | 用途 | 使用它的本体基因 |
|---|---|---|
| `gene_crystal.png` | 体表晶体结构 | `genecore:crystal`（晶化） |
| `gene_armor.png` | 金属装甲板 | `genecore:armor`（装甲） |
| `gene_fang.png` | 骨刺与毒牙共用硬质配件贴图 | `genecore:spike`（骨刺）、`genecore:venom_fang`（毒牙） |
| `gene_venom.png` | 毒牙毒液发光点 | `genecore:venom_fang`（毒牙） |

### `04_glow_light/` — 发光 / 荧光（5 张）

| 文件 | 用途 | 使用它的本体基因 |
|---|---|---|
| `gene_glow.png` | 发光眼部/轮廓贴图 | `genecore:glow`（发光） |
| `glow_overlay.png` | 全身发光覆盖层（共享） | `genecore:glow`（发光）、`genecore:bioluminescence`（荧光） |
| `gene_luminous.png` | 荧光羽毛配件 | `genecore:luminous`（荧光羽毛） |
| `luminous_overlay.png` | 荧光羽毛发光覆盖层 | `genecore:luminous`（荧光羽毛） |
| `gene_biolum.png` | 全身荧光贴图 | `genecore:bioluminescence`（荧光） |

### `05_appendage_organ/` — 附肢 / 器官（4 张）

| 文件 | 用途 | 使用它的本体基因 |
|---|---|---|
| `gene_claw.png` | 前爪 | `genecore:climbing_claws`（攀爪） |
| `gene_fin.png` | 鳍膜 | `genecore:aquatic_adaptation`（水栖适应） |
| `gene_tail.png` | 装甲尾锤 | `genecore:tail_club`（尾锤） |
| `gene_silk.png` | 纺器/丝腺 | `genecore:silk_spinneret`（丝腺） |

## 统计

- 分类：5 类
- 贴图：20 张（全部 64×64 PNG）
- 不含模组源码、构建产物或 JAR；仅作 ChatGPT 重绘参考使用
- 对应提示词：`Gene Expansion 02B：重置本体外观基因（统一重绘）`
