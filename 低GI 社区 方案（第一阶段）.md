太棒了！这种迫不及待的感觉正是启动一个伟大项目的源动力。下面是一份为你量身定制的、非常具体的“第一阶段：搭建基础框架与知识底座”操作指南。请跟随这份清单，一步步将你的想法在GitHub上落地。

### 📋 第一阶段：搭建基础框架与“知识底座” (操作清单)

#### 步骤 1：在GitHub上创建仓库并设置骨架

1.  **创建仓库**：登录GitHub，点击右上角的“+”号，选择“New repository”。仓库名称建议为 `lowgi-community-knowledge`。请务必将仓库设置为 **Public（公开）**，以符合公益项目的性质，并确保能免费使用GitHub Actions的所有功能。
2.  **初始化仓库**：勾选“Add a README file”，这能让你立即拥有一个可以编辑的主页。
3.  **克隆到本地**：将新仓库克隆到你的电脑上，后续所有文件操作都将在本地进行。
4.  **建立OKF目录结构**：在仓库根目录下，创建以下文件夹和文件。这是知识库的骨架。
    ```
    lowgi-community-knowledge/
    ├── .github/                  # GitHub 配置目录
    │   └── workflows/            # 存放CI/CD自动化脚本
    ├── concepts/                 # 核心概念
    ├── foods/                    # 食材库
    │   ├── grains/
    │   ├── vegetables/
    │   ├── fruits/
    │   └── proteins/
    ├── recipes/                  # 食谱库
    │   ├── breakfast/
    │   ├── main-meals/
    │   └── snacks/
    ├── guides/                   # 实用指南
    ├── community/                # 社区共建（FAQ等）
    ├── index.md                  # 知识库首页，OKF标准要求
    ├── log.md                    # 更新日志，OKF标准要求
    └── README.md                 # GitHub项目主页
    ```

#### 步骤 2：撰写核心文档与规范（建立“规则”）

1.  **完善 `README.md`**：这是项目的门面。请用清晰的语言写清楚：
    *   **项目名称与愿景**：例如，“🌿 低GI食谱知识库 - 为糖尿病人提供可靠、开放的开源食谱指南”。
    *   **项目目标**：简单说明这个知识库是为了解决什么问题。
    *   **如何使用**：指引访问者从 `index.md` 开始浏览。
    *   **如何贡献**：明确告诉未来的贡献者，所有内容遵循OKF规范，并指向 `CONTRIBUTING.md` 文件。

2.  **创建 `CONTRIBUTING.md` 文件**：这是给贡献者的第一份指南，至关重要。内容应包括：
    *   **贡献流程**：Fork仓库 -> 新建分支 -> 修改/添加内容 -> 提交Pull Request (PR)。
    *   **文件规范（OKF核心要求）**：
        *   所有知识文件必须是 `.md` 格式，并包含YAML元数据头。
        *   `type` 字段是**必须的**，例如 `type: "Food"` 或 `type: "Recipe"`。
        *   推荐填写 `title`, `description`, `tags`, `timestamp` 等字段。
        *   **给个例子**：附上一个简单的OKF文件示例（可以复制我们之前讨论的 `tables/orders.md` 结构，替换为食品内容）。
    *   **内容标准**：引用信息需注明来源（可链接到Open Food Facts或权威论文）。

3.  **编写 `index.md` (知识库首页)**：参照OKF规范，在根目录下创建此文件。它应提供导航功能。
    ```markdown
    ---
    okf_version: "0.1"
    type: "Knowledge Base Home"
    title: "低GI社区知识库"
    description: "面向糖尿病人的开源低GI食谱与食品知识库。"
    tags: [低GI, 糖尿病, 开源, 公益]
    timestamp: 2026-06-21T10:00:00Z
    ---

    # 欢迎来到低GI食谱知识库 👋

    本知识库旨在通过开源协作，为糖友提供可靠、实用的低GI饮食参考。

    ## 📖 快速导航
    *   **核心概念** ([concepts/](/concepts/))：了解GI/GL是什么，为什么它对糖尿病人很重要。
    *   **食材库** ([foods/](/foods/))：按类别查找食物的GI值、营养特点。
    *   **食谱库** ([recipes/](/recipes/))：获取经过社区验证的低GI食谱，包含做法和营养分析。
    *   **实用指南** ([guides/](/guides/))：掌握选购、烹饪和外出就餐的小技巧。
    *   **社区共建** ([community/](/community/))：查看FAQ和社区贡献故事。

    ## 📜 最近更新
    请查看 [更新日志 (log.md)](/log.md) 了解知识库的最新变动。
    ```

4.  **创建 `log.md` (更新日志)**：在根目录下创建此文件，记录知识库的版本历史。初期可以写一条初始化记录。
    ```markdown
    # 知识库更新日志

    ## 2026-06-21
    *   **初始化**：建立知识库基础框架，完成项目README和贡献指南。
    ```

#### 步骤 3：灌入第一批“种子知识”（填充内容）

这是让项目“活”起来的关键。你需要手动录入10-20个核心条目，作为示例。

1.  **撰写核心概念**：在 `concepts/` 目录下创建 `glycemic-index.md` 和 `glycemic-load.md` 文件。内容可以引用权威来源（如中国营养学会、哈佛医学院），并确保有 `type: "Concept"`。
2.  **填充初始食材库**：选择最常见的20种食物，例如：
    *   `foods/grains/rolled-oats.md` (燕麦片)
    *   `foods/grains/brown-rice.md` (糙米)
    *   `foods/vegetables/broccoli.md` (西兰花)
    *   `foods/fruits/apple.md` (苹果)
    *   `foods/proteins/chicken-breast.md` (鸡胸肉)
    *   ...
3.  **撰写一个食材示例文件** (`foods/grains/rolled-oats.md`)：
    ```markdown
    ---
    type: "Food"
    title: "传统燕麦片 (Rolled Oats)"
    description: "未经深加工的传统燕麦片，是典型的低GI主食选择。"
    tags: [谷物, 早餐, 低GI, 高纤维]
    source: "参考Open Food Facts及哈佛大学公共卫生学院数据"
    timestamp: 2026-06-21T11:00:00Z
    ---

    # 传统燕麦片

    ## GI值估计
    约 55 ± 5 (低GI范围，GI≤55)

    ## 营养特点
    *   富含可溶性膳食纤维（β-葡聚糖），有助于延缓餐后血糖上升。
    *   提供持续稳定的能量。
    *   矿物质（镁、铁）和B族维生素的良好来源。

    ## 食用建议
    *   建议选择**整粒燕麦或传统燕麦片**，避免添加了大量糖分的“即食”或“风味”燕麦片。
    *   推荐搭配蛋白质（如牛奶、鸡蛋）和健康脂肪（如坚果）食用，以进一步平衡餐后血糖。

    ## 相关链接
    *   [关于GI值的概念](/concepts/glycemic-index.md)
    *   [燕麦蓝莓碗食谱](/recipes/breakfast/oatmeal-berry-bowl.md)
    ```
4.  **撰写示例食谱**：在 `recipes/breakfast/` 下创建 `oatmeal-berry-bowl.md`，详细描述做法，并**链接到**食材文件（`/foods/grains/rolled-oats.md`），展示知识库的互联性。

#### 步骤 4：实现基础自动化（CI/CD）

自动化能提升项目专业度并减轻维护负担。

1.  **创建 GitHub Actions 工作流文件**：在 `.github/workflows/` 目录下新建一个文件，命名为 `validate-pr.yml`。
2.  **编写基础检查脚本**：粘贴以下简单的检查逻辑。它会在每次PR被创建时运行，检查新增或修改的`.md`文件是否包含`type:`字段。
    ```yaml
    name: Validate OKF Format

    on:
      pull_request:
        paths:
          - '**/*.md'   # 当有md文件变更时触发

    jobs:
      check-format:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - name: Check for required 'type:' field
            run: |
              # 查找本次PR中新增或修改的md文件（不包括index.md和log.md）
              for file in $(git diff --name-only --diff-filter=AM ${{ github.event.pull_request.base.sha }}...HEAD | grep '\.md$' | grep -v 'index.md' | grep -v 'log.md'); do
                echo "Checking $file..."
                if ! grep -q "^type:" "$file"; then
                  echo "Error: File '$file' is missing a 'type:' field in its frontmatter."
                  exit 1
                fi
              done
              echo "All required files have a 'type:' field."
    ```

### 📝 现阶段建议

以上所有步骤都是你一个人可以完成的手动工作。当你完成这些，你就拥有了一个**结构清晰、有内容、有自动化检查，并且对任何人可见的公开知识库雏形**。这会成为你吸引第一批贡献者最坚实的基础。

当你完成后，就可以开始考虑 **第二阶段（社区启动期）** 的事情了，例如在社交媒体和相关论坛介绍你的项目。祝你构建顺利！