# 打包说明 — xiaoben-yanxiu

> 打包时间：2026-12-01
> 版本：1.0.0
> 依据：WorkBuddy 开放平台 Skill 规范（SKILL.md 必需 name + description；市场字段 description_zh / description_en / version / author / display_name / display_name_en；官方 skill-creator 要求 agent_created: true）

## 一、两个包，分别对应两种用途

| 文件 | 大小 | 顶层结构 | 用途 |
|---|---|---|---|
| `xiaoben-yanxiu.zip` | 192 KB | 第一层直接是 `SKILL.md` | **上传开放平台 / SkillHub 用**。平台解析要求根目录直接可见 SKILL.md，多套一层会报解析失败 |
| `xiaoben-yanxiu-local.zip` | 194 KB | 第一层是 `xiaoben-yanxiu/` | **发给同事本地安装用**。解压到 `~/.workbuddy/skills/` 后即为 `skills/xiaoben-yanxiu/SKILL.md` |

两个包内容完全一致（42 个文件），只是压缩时是否带上目录名这一层不同。

## 二、包内结构

```
（市场版根目录）
├── SKILL.md                       # 入口：YAML 头 + 9 个章节（141 行）
├── LICENSE.txt                    # 版权与引用说明
├── BUILD_MANIFEST.json            # 构建清单（可追溯 Bundle 版本与哈希）
└── references/
    ├── capabilities/              # 35 张能力卡
    │   ├── four-step-implementation.md
    │   ├── needs-analysis-four-dimensions.md
    │   ├── topic-screening-and-series.md
    │   ├── kirkpatrick-four-levels-delayed.md
    │   └── ...（共 35 张）
    ├── capability-index.md        # 完整意图与关键词索引
    ├── cheatsheet.md              # 决策规则速查
    ├── glossary.md                # 30 条术语词典
    └── overview.md                # 整书理解（骨架/术语/批判）
```

## 三、SKILL.md 的 YAML 头字段

```yaml
name: xiaoben-yanxiu                                  # 小写 kebab-case，必需
description: |                                        # 运行时触发用，必需
description_zh: |                                     # 市场中文描述
description_en: |                                     # 市场英文描述
version: 1.0.0                                        # 三段式，写 1.2 会报错
author: 李亚威
display_name: 校本研修设计实施
display_name_en: School-based Research Design & Implementation
license: Complete terms in LICENSE.txt
agent_created: true                                   # 官方要求：便于后续 skill_manage 修改/删除
metadata:
  cangjie.generated-by / variant / bundle-id / capability-count / entrypoint-count
```

## 四、校验结果

| 校验器 | 结果 |
|---|---|
| 官方 `quick_validate.py` | `Skill is valid!` |
| 官方 `package_skill.py` | 打包成功（采用带目录层方案） |
| cangjie `validate_skill_pack.py` | 0 errors, 0 warnings（40 个 md 全部通过） |
| zip 结构自检 | 市场版根目录含 SKILL.md ✅；35 张能力卡齐全 ✅ |

## 五、上架前还要准备的材料（平台侧，不在 zip 内）

按开放平台实际要求，除 zip 外通常还需：

1. **技能名称与一句话简介**（中英各一）——可直接用 `display_name` / `description_zh`
2. **分类与标签**——建议：教育 / 教师发展 / 教研管理
3. **使用示例 2–3 条**——可直接取 `test-prompts.json` 里 should_trigger 的前三条：
   - "我们教研组这学期想搞个研修，主题还没定下来，从哪儿下手啊？"
   - "帮我写一份校本研修方案，下周一要交到区里"
   - "研修做完了，校长问我到底有没有效果"
4. **图标**——建议 512×512 PNG；若不做，平台可能用首字母占位
5. **定价与计费**——免费或付费，按平台灰度能力填写

## 六、本地安装与验证

```bash
# 方式一：用本地版包
unzip xiaoben-yanxiu-local.zip -d ~/.workbuddy/skills/

# 方式二：直接复制目录
# 安装位置：~/.workbuddy/skills/xiaoben-yanxiu
```

安装后在对话里说一句「我们教研组这学期要做研修，从哪开始」，应能触发并走到「执行流程 → 定位能力卡 → 四步流程」。

## 七、版本与更新

- 当前 `version: 1.0.0`
- 更新流程：改 Bundle（`.cangjie/capabilities/verified.yaml` 或 `cards/`）→ 重编译 → 改 `version` → 重新打包
- 不要手改 `dist/` 下的 SKILL.md：编译器有生成目录只读保护，手改会被拦截
