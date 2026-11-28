# RUN.md — 三步跑通

> 这是填写范例。你要交的 `RUN.md` 结构一样，但命令、路径、期望值要换成你自己项目里的真实内容。
> 判断标准只有一条：**一个没看过你代码的人，照着这份文件能在 30 分钟内跑出一样的结果。**

## 前提（不算步骤，但要写清）

- 已安装 Miniconda（Windows 用 PowerShell 或 Anaconda Prompt）
- 已拿到仓库：

```bash
git clone <你的仓库地址>
cd ai-project
```

---

## 第 1 步：建环境（约 3 分钟）

```bash
conda env create -f environment.yml
conda activate aieng
```

**期望看到**：最后几行有 `done` 字样；提示符前面出现 `(aieng)`。

**如果卡住**：提示「无法将 conda 项识别为 cmdlet」→ 执行一次 `conda init powershell`，**关掉终端重开**。

---

## 第 2 步：跑一条命令（约 1 分钟）

```bash
python scripts/hello_ai.py --seed 42
```

**期望看到**（最后两行）：

```
HH:MM:SS | INFO    | 测试集准确率 accuracy=0.9xxx
HH:MM:SS | INFO    | 产物已写入 outputs\run-<时间戳>
```

> 准确率的具体数字因人而异，只要在 0.9 以上就正常。iris 是个很小很干净的玩具数据集，别把高分当成模型好。

---

## 第 3 步：确认结果（约 10 秒）

```bash
ls outputs            # Windows PowerShell 用: dir outputs
cat outputs/run-*/metrics.json
```

**期望看到**：一个 `run-<时间戳>/` 目录，里面有 `train.log` 和 `metrics.json`；`metrics.json` 内容形如：

```json
{
  "run_id": "20260301-143012",
  "seed": 42,
  "test_size": 0.2,
  "accuracy": 0.9667
}
```

再跑一次、换成 `--seed 7`，`outputs/` 下就应该有**两个**目录、**两份** `metrics.json`，其中 `seed` 字段不同。

---

## 我的环境（提交时要写）

| 项 | 值 |
| --- | --- |
| 操作系统 | Windows 11 / macOS 14 / Ubuntu 22.04 |
| Python | 3.11.x |
| 解释器路径 | `C:\Users\<你>\.conda\envs\aieng\python.exe` |
| conda 版本 | `conda --version` 的输出 |

## 已知问题

- 第一次 `conda env create` 走了约 6 分钟（校园网慢），不是卡死，别中断。
- 在 WSL 里跑时 `outputs` 的路径分隔符是 `/`，脚本里已用 `pathlib` 处理，无需改代码。

## 下一步

如果还有两天，会先补一件事：给 `hello_ai.py` 加一个 `--model` 参数，把逻辑回归换成随机森林做一次对照——现在是硬编码的，改起来要动代码。
