# Codex 角色立绘管线实战复盘 — 调研落地报告

> 调研时间：2026-05-07
> 来源：微信公众号「青猫猫」《我让 Codex 自己孵了一只宠物，让我看到了游戏资产自动化的未来》
> 在线地址：https://mp.weixin.qq.com/s/A2g__y7afhLmRoJMKwcJ3A

---

## 一、核心结论

用 Codex（OpenAI 的 AI 编程助手）+ sub-agent 批次生成管线，在 **7 小时**内完成了原本需要 **5-6 个美术干半年（50 万成本）** 的游戏角色立绘任务：

| 维度 | 传统方式 | Codex 管线 |
|------|---------|-----------|
| 角色数量 | 153 张 | 153 张 |
| 耗时 | 5-6 个月 | **7 小时** |
| 成本 | **50 万**（台面价） | **30 元**（API 费用） |
| 直用率 | — | **98%** 不用返工 |
| 人工干预 | 全程需美术参与 | **0 干预**（自动流水线） |

---

## 二、问题背景与解决思路

### 2.1 任务描述
游戏中有 200+ 个 NPC 小人（Q 版 icon，用于游戏场景），需要在对话/招募界面生成**高清立绘**（1024×1536，PNG 透明底），风格要求：手绘航海绘本感 + 轻卡通 + 复古厚涂。

### 2.2 批量角色生成的三大难题

| 问题 | 表现 | 解决思路 |
|------|------|---------|
| **风格漂移** | 前 20 张像同一游戏，后 80 张像不同项目 | 先写 artstyle.md 固定风格约束 |
| **角色串形象** | 帽子/发色/服装/道具混淆，玩家认不出 | 原 icon 当身份锚点，提取角色特征关键词 |
| **验收失控** | 文件尺寸/命名/清单回写靠记忆漏掉 | 每批闭环 QA + 基于文件系统的清单管理 |

### 2.3 核心洞察：不是"生成任务"而是"生产系统"

> 没有让 Codex 一口气"帮我生成 155 张图"，而是先把问题改写成一个**资产生产系统**。

这个思路转换是整个方案成功的关键：

```
任务视角：生成155张图 → 给AI一句话 → 等待 → 验收155张
系统视角：建立生产管线 → 规则驱动 → 分批闭环 → 质量稳定交付
```

---

## 三、Codex 管线的四步设计

### 第一步：先写规则，再开始生成

生成前准备三类文档：

```
artstyle.md     → 项目整体美术风格（手绘航海绘本感/轻卡通/复古冒险氛围）
artrule.md      → 具体资产生成规格（尺寸/格式/命名/验收标准/重试约束）
角色清单.md    → 唯一生产清单+回写入口（原始 icon + 角色特征关键词）
```

**artstyle.md** 的作用：让 AI 理解"项目气质"，不是每次临时描述。
**artrule.md** 参考了 Codex hatch-pet 的 skill.md 格式，详细规定了：
- 输出尺寸：1024×1536
- 格式：PNG 透明底，RGBA 通道
- 命名：`role_XXX_portrait.png`
- 不合格时的重试约束

**角色清单.md** 的作用：
- Codex 阅读原始 NPC icon，总结每个角色的**特征关键词**
- 例：红卷发/蓝外套/干练冒险者
- 作为生成时的"身份锚点"，保证生成立绘与原角色一致

### 第二步：原 icon 当身份锚点

宠物生成的核心设计：**先确定主参考图，再用它约束后续动作**。

迁移到角色立绘：
- 每个角色的 UI icon 是**身份锚点**
- 生成立绘时必须读取 icon，保留关键识别信息：
  - 发色、胡子、帽子和头饰
  - 服装主色和职业气质
  - 武器、围巾、围裙、护目镜等标志性道具
  - 角色定位（海盗/厨师/军官/医师等）

> 这比单纯写"生成一个航海风角色立绘"要稳定得多。因为每张图都有明确源头，生成结果不是自由发挥，而是在已有角色设计上做升格。

### 第三步：分批次 + 每角色独立 sub-agent

```
每批最多 5 个角色
每个角色单独启动 1 个 sub-agent
每个 sub-agent 只负责 1 个角色
本批生成完，主线程统一验收
验收通过后回写清单
关闭本批旧 sub-agent
再开启下一批新的 5 个 sub-agent
```

**五个设计目的：**

| 设计 | 解决什么问题 |
|------|------------|
| 每批 ≤5 个 | 避免上下文过载导致风格稀释 |
| 每角色独立 agent | 并行生成 + 隔离防止串形象 |
| 主线程统一 QA | 保持交付口径一致 |
| 回写清单后关旧 agent | 防止状态混乱和上下文污染 |
| 文件系统记录 | 进度/经验不依赖可能被压缩的上下文 |

### 第四步：每批完整 QA 闭环

```
宠物工作流的闭环：规格验证 → spritesheet 合成 → 预览检查
角色立绘的闭环：
  1. 文件是否存在
  2. 尺寸规格是否合规（大/小/透明度）
  3. 角色特征是否与原 icon 一致
  4. 整体风格是否仍符合 artstyle
  5. 与之前生成角色重复度是否过高
  6. 路径是否回写到角色清单
```

**关键规则：上一批没有验收/回写/关闭旧 agent，就不能提前开下一批。** 防止批量滚动后"哪张验过/哪张返工过/哪张写回表了"的混乱。

**每批生成 QA 预览图**：把 5 个角色并排放在一起看，风格漂移在组内对比时最明显。

---

## 四、失败案例分析

| 失败 | 根因 | 教训 |
|------|------|------|
| 角色性别搞错（红卷发女性→男性） | 原 icon 太小，AI 误读特征 | 生成前 review 角色关键词提取结果 |
| 生图特征抓取错误 | 未 review 角色清单提取质量 | 关键词提取阶段应有人工复核 |

作者反思：为了保持 0 干预（偷懒），甚至没有 review 关键词提取结果。这些在角色列表处理阶段稍微 review 一下就可以避免。

---

## 五、与我们现有工具链的对比分析

### 5.1 现有 Route C vs Codex 管线

我们已有的 `ai-video-pipeline` skill 中 Route C 正是受此文启发而写。但 Codex 方案有以下关键差异：

| 维度 | 我们现有 Route C | Codex 管线 | 差距 |
|------|-----------------|-----------|------|
| **Agent 能力** | GLM 推理模型（sub-agent 深度有限） | Codex（强编程+强推理） | Codex 的 sub-agent 可以真正执行文件操作、验收脚本 |
| **身份锚点** | 文本描述 | **原图 icon 作为视觉锚点** | 我们缺少"原图输入"能力 |
| **质检闭环** | 描述性 QA | **确定性脚本检查**（文件存在/尺寸/透明度） | 我们缺自动化检查脚本 |
| **清单管理** | 手动维护 | Codex 自己总结关键词 + 自动回写 | 我们缺这个自动化机制 |
| **批次控制** | 有 | 有 | 持平 |

### 5.2 我们缺失的关键能力

```
Codex 管线需要的  |  我们现状           |  差距
-----------------|---------------------|------------------
原图 icon 输入    |  Pollinations 生图   |  ❌ 缺原图锚定机制
关键词提取 Agent  |  LLM 文本生成        |  ⚠️ 可用 GLM 但未集成
确定性验收脚本    |  纯人工检查          |  ❌ 缺文件/尺寸/透明度检查脚本
多 Agent 并行调度 |  delegate_task 有限 |  ⚠️ 受 GLM sub-agent 深度限制
自动回写清单      |  手动维护           |  ❌ 缺文件系统写回机制
```

### 5.3 我们工具链对应解决方案

| 能力缺失 | 可用工具 | 实现方式 |
|---------|---------|---------|
| 原图锚定 | Pollinations AI | 生图时传入"角色特征关键词"作为 prompt |
| 关键词提取 | GLM-5.1 | 让 LLM 阅读原始 icon 的文字描述，提取特征 |
| 确定性验收脚本 | Python stdlib | `Pillow` 检查尺寸/透明度/文件存在 |
| 多 Agent 并行 | `delegate_task` | 每角色 1 个 sub-agent 并行 |
| 自动回写清单 | `patch` 或 Python | 每批结束后用 patch 更新角色清单 md |
| 批次控制 | `cronjob` 或循环脚本 | 主 Agent 循环控制每批节奏 |

---

## 六、落地实施方案

### 6.1 推荐架构

```
┌─────────────────────────────────────────────────────────┐
│  主 Agent（GLM-5.1 / Codex 等）                          │
│  职责：artstyle.md + artrule.md → 分批调度 → QA → 回写   │
└────────────────────┬────────────────────────────────────┘
                     │ 每批 5 个角色，并行启动
     ┌───────────────┼───────────────┬───────────────┐
     ▼               ▼               ▼               ▼
  Sub-agent 1   Sub-agent 2     Sub-agent 3     Sub-agent 4
  (角色001)     (角色002)       (角色003)       (角色004)
     │               │               │               │
     ▼               ▼               ▼               ▼
  Pollinations   Pollinations   Pollinations   Pollinations
  生成立绘       生成立绘       生成立绘       生成立绘
     │               │               │               │
     ▼               ▼               ▼               ▼
  本地磁盘       本地磁盘       本地磁盘       本地磁盘
  role_001.png   role_002.png   role_003.png   role_004.png
     └───────────────┴───────────────┬───────────────┘
                                    ▼
                    QA 脚本检查（主 Agent 执行）
                    1. 文件存在
                    2. 尺寸=1024×1536
                    3. 透明度=RGBA
                    4. 风格一致性（人工/AI 判断）
                    5. 回写到角色清单.md
                                    │
                                    ▼
                              下一批 / 交付
```

### 6.2 核心脚本设计

#### 角色特征提取脚本（Python）

```python
#!/usr/bin/env python3
"""
从原始 NPC icon 描述提取角色特征关键词
输入：角色描述文本 + 原 icon 图像路径（如有）
输出：角色清单.md 条目
"""
import json, sys

def extract_character_keywords(npc_description: str) -> dict:
    """用 GLM-5.1 API 提取角色特征"""
    # 使用我们的 API relay
    # ...

def main():
    npcs = [
        "红卷发女性，蓝外套和靴子，干练冒险者，背包，海盗风格",
        "络腮胡男性，黑色礼服，礼帽，贵族气质，持手杖",
        # ...
    ]
    
    for npc in npcs:
        keywords = extract_character_keywords(npc)
        print(f"- {keywords['name']}: {keywords['prompt_suffix']}")

if __name__ == "__main__":
    main()
```

#### QA 验收脚本（Python Pillow）

```python
#!/usr/bin/env python3
"""
角色立绘 QA 检查脚本
检查：文件存在 / 尺寸正确 / 透明度合规 / 命名合规
"""
from PIL import Image
import os, sys

def qa_asset(filepath: str) -> dict:
    """返回 (passed: bool, reason: str)"""
    errors = []
    
    if not os.path.exists(filepath):
        return False, f"文件不存在: {filepath}"
    
    try:
        img = Image.open(filepath)
        w, h = img.size
        
        if (w, h) != (1024, 1536):
            errors.append(f"尺寸错误: {w}x{h}，期望 1024x1536")
        
        if img.mode != 'RGBA':
            errors.append(f"通道错误: {img.mode}，期望 RGBA")
        
        # 检查是否有透明像素
        if img.mode == 'RGBA':
            alpha = img.split()[3]
            if alpha.getextrema()[0] == 255:
                errors.append("警告: 没有透明像素，可能是背景色残留")
        
        # 检查文件大小（合理范围 100KB-5MB）
        size_kb = os.path.getsize(filepath) / 1024
        if size_kb < 100:
            errors.append(f"文件过小: {size_kb:.0f}KB，可能生成失败")
        elif size_kb > 5000:
            errors.append(f"文件过大: {size_kb:.0f}KB，可能有多余数据")
    
    except Exception as e:
        return False, f"打开失败: {e}"
    
    return (True, "OK") if not errors else (False, "; ".join(errors))

# 批量检查
results = []
for i in range(1, 11):
    filepath = f"/tmp/assets/role_{i:03d}_portrait.png"
    passed, reason = qa_asset(filepath)
    results.append((i, passed, reason))
    status = "✅" if passed else "❌"
    print(f"{status} role_{i:03d}: {reason}")
```

### 6.3 批次调度伪代码

```python
#!/usr/bin/env python3
"""
主 Agent 调度逻辑
每批 5 个角色，并行生成，闭环 QA，回写后开下一批
"""
from delegate_task import delegate_task
import patch, json, os

BATCH_SIZE = 5
ASSETS_DIR = "/tmp/game-assets"
ARTSTYLE = open("artstyle.md").read()
ART_RULE = open("artrule.md").read()
CHARACTER_LIST = open("角色清单.md").read()  # Markdown 表格

def load_character_list(path):
    """解析角色清单，返回角色字典列表"""
    # 格式：| ID | 名称 | 特征描述 | 状态 |
    ...

def save_character_list(path, characters):
    """回写角色清单"""
    markdown = "| ID | 名称 | 特征描述 | 状态 |\n|---|---|---|---|\n"
    for c in characters:
        markdown += f"| {c['id']} | {c['name']} | {c['desc']} | {c['status']} |\n"
    with open(path, 'w') as f:
        f.write(markdown)

def batch_generate(characters):
    """并行生成一批角色立绘"""
    tasks = [
        {
            "goal": f"生成角色立绘: {c['name']}",
            "context": f"角色特征: {c['desc']}\n风格要求: {ARTSTYLE}\n生成规格: {ART_RULE}\n输出路径: {ASSETS_DIR}/role_{c['id']:03d}_portrait.png"
        }
        for c in characters
    ]
    delegate_task(tasks=tasks)  # 并行 5 个

def qa_batch(characters):
    """QA 检查一批"""
    failed = []
    for c in characters:
        filepath = f"{ASSETS_DIR}/role_{c['id']:03d}_portrait.png"
        from qa_check import qa_asset
        passed, reason = qa_asset(filepath)
        if not passed:
            c['status'] = f"❌ QA失败: {reason}"
            failed.append(c)
        else:
            c['status'] = "✅ 已交付"
    return failed

def main():
    characters = load_character_list("角色清单.md")
    pending = [c for c in characters if c['status'] == "待生成"]
    
    while pending:
        batch = pending[:BATCH_SIZE]
        pending = pending[BATCH_SIZE:]
        
        print(f"\n开始生成批次: {[c['id'] for c in batch]}")
        
        # 1. 生成
        batch_generate(batch)
        
        # 2. QA
        failed = qa_batch(batch)
        
        # 3. 处理失败（重开 agent 重试）
        for c in failed:
            print(f"重试角色 {c['id']}")
            retry_generate(c)
            _, reason = qa_asset(f"{ASSETS_DIR}/role_{c['id']:03d}_portrait.png")
            if reason == "OK":
                c['status'] = "✅ 已交付"
        
        # 4. 回写清单
        save_character_list("角色清单.md", characters)
        
        print(f"批次完成，剩余待生成: {len(pending)}")

if __name__ == "__main__":
    main()
```

---

## 七、与 Mesh2Motion 的结合可能性

青猫猫在文末提到：

> 下一步，我可能会尝试更多自动化管线的建立：比如**动画绑定**，场景管理，UI 自动化等。

我们刚刚验证的 **Mesh2Motion** 正好可以补上「动画绑定」这一环：

```
角色立绘管线（Route C）          动画绑定管线（Mesh2Motion）
         │                                    │
         ▼                                    │
    角色立绘 1024×1536 PNG                    │
         │                                    │
         ▼                                    │
    AI 骨骼绑定（Mesh2Motion）─────────────► 角色动画 GLB
                                              │
                                              ▼
                                        导出 GLB 动画
                                        接入游戏引擎
```

**具体场景**：
- 153 个角色都已有 Q 版 icon
- 对每个角色用 Route C 生成高清立绘
- 对每个角色用 Mesh2Motion 绑定骨骼 + 应用 Idle/Walk/Run 等基础动画
- 导出 GLB，直接用于游戏引擎（Three.js / Babylon.js / Unity GLTF）

---

## 八、综合评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 方法论完整性 | ⭐⭐⭐⭐⭐ | 四步设计严密，QA 闭环思维极强 |
| 可落地性 | ⭐⭐⭐⭐ | 思路清晰，缺确定性验收脚本和自动回写机制 |
| 成本效率 | ⭐⭐⭐⭐⭐ | 30 元 vs 50 万，量级碾压 |
|与我们工具链整合 | ⭐⭐⭐ | 有 gap，原图锚定和脚本化验收是短板 |
| 规模化潜力 | ⭐⭐⭐⭐ | 分批 + 并行 + 闭环，可扩展到更大规模 |

**综合：4/5** — 方法论非常值得借鉴，落地需要补齐验收脚本和回写机制。

---

## 九、落地行动计划

### 第一步（立即可做）
- [ ] 用 Pollinations + 关键词 prompt 测试生成 3-5 张角色立绘
- [ ] 写 QA 检查脚本（Pillow 尺寸/透明度/文件存在）
- [ ] 建立 artstyle.md + artrule.md 模板

### 第二步（1-2 天）
- [ ] 实现角色清单.md 自动解析和回写
- [ ] 用 delegate_task 并行生成 5 个角色立绘
- [ ] 运行 QA 脚本验证第一批

### 第三步（集成 Mesh2Motion）
- [ ] 将 Mesh2Motion 骨骼绑定加入管线
- [ ] 立绘 → 自动骨骼绑定 → GLB 动画导出

### 第四步（长期）
- [ ] 支持同一角色的多动作变体（Idle/Walk/Run/Attack）
- [ ] UI 自动化生成（按钮/面板等）
- [ ] 场景资产管理

---

## 十、参考资料

- 原文：https://mp.weixin.qq.com/s/A2g__y7afhLmRoJMKwcJ3A（需微信验证）
- Codex hatch-pet 技能：OpenAI Codex 官方文档
- 我们的 ai-video-pipeline skill：`ai-video-pipeline`
- Mesh2Motion 调研报告：`mesh2motion-research`
