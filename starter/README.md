# 项目一启动包（starter kit）

这是《AI算法工程实践》第 1 次课「实践项目一」的起手材料。里面**只有两个脚本和几份模板**，其余目录结构请你自己建——建目录本身就是任务的一部分。

## 目录里有什么

```
starter/
├── README.md            ← 你正在看的这份
├── RUN.md               ← 「跑通说明」的填写范例（任务提交物 ③）
├── environment.yml      ← 环境清单模板（正式作业请用 conda env export 生成）
├── .gitignore           ← 复制到你的项目根目录
└── scripts/
    ├── check_env.py     ← 环境自检，任务 A 要用
    └── hello_ai.py      ← 第一个可运行程序，任务 C 要用
```

## 怎么用

1. 在你自己电脑上新建项目目录 `ai-project/`；
2. 把本文件夹里的 `.gitignore`、`environment.yml`、`scripts/` 复制进去；
3. 按 `RUN.md` 的三步走一遍；
4. `git init`，把整个 `ai-project/` 变成你的仓库。

> **别直接在本文件夹里干活。** 这里是只读的素材，你的作业要建一个自己的仓库。

## 这两个脚本分别在干什么

| 脚本 | 作用 | 验收看什么 |
| --- | --- | --- |
| `check_env.py` | 打印 Python 版本、解释器路径、关键包版本 | 输出里**必须有「解释器」那一行**——它证明你是在 `aieng` 环境里跑的 |
| `hello_ai.py` | 一个「可复现」的最小 AI 程序：参数、种子、日志、产物 | `outputs/` 下出现 **两个 run 目录**，各带一份 `metrics.json` |

`hello_ai.py` 里算法只有 4 行（`load_iris` → `train_test_split` → `LogisticRegression` → `accuracy_score`），其余全是工程外壳：命令行参数、随机种子、日志落盘、按次生成产物目录。**这正是本课要教的比例。**

算法部分现在看不懂没关系——第 2 次课会拆开讲。今天的重点是：**同样的命令跑两次，产物必须各自独立、互不覆盖。**

## 三个常见坑

1. **在错误的解释器里跑**。症状：`ModuleNotFoundError: No module named 'sklearn'`。先看 `check_env.py` 打出的解释器路径，再对 VS Code 右下角的解释器。
2. **两次跑在同一秒**。`hello_ai.py` 会自动加 `-01` 后缀避免覆盖；如果你自己写时间戳目录，务必处理这个冲突。
3. **手写 `metrics.json`**。它是脚本写出来的，不是抄的。验收会比对两份文件里的 `run_id` 和参数。

## 下一步

跑通之后，回到讲义 §8.2，检查四份提交物是否齐全：环境说明、仓库链接、`RUN.md`、两份 `metrics.json`（外加一张 `git log --oneline` 截图）。
