# 皇帝的新衣：如何用200行代码编写Claude Code

> 原文地址：[The Emperor Has No Clothes: How to Code Claude Code in 200 Lines of Code](https://www.mihaileric.com/The-Emperor-Has-No-Clothes/)

![皇帝的新衣](./emperor_no_clothes.jpeg)

如今，AI 编程助手感觉就像魔法一样。你用有时甚至语无伦次的英语描述你想要什么，它们就能读取文件、编辑你的项目，并写出可运行的代码。

但事实是：这些工具的核心并不是魔法。它只是大约200行简单的 Python 代码。

让我们从零开始构建一个功能完整的编程智能体。

## 心智模型

在写任何代码之前，让我们先理解当你使用编程智能体时实际发生了什么。它本质上就是与一个拥有工具箱的强大 LLM 进行对话。

1. **你**发送一条消息（"创建一个包含 hello world 函数的新文件"）
2. **LLM** 判断它需要一个工具，并返回一个结构化的工具调用（或多个工具调用）
3. **你的程序**在本地执行该工具调用（实际创建文件）
4. **结果**被发送回 LLM
5. **LLM** 使用该上下文继续或作出响应

这就是整个循环。LLM 从未真正接触你的文件系统。它只是*请求*事情发生，而你的代码使其发生。

## 你需要的三个工具

我们的编程智能体从根本上需要三种能力：

- **读取文件**，这样 LLM 可以查看你的代码
- **列出文件**，这样它可以浏览你的项目
- **编辑文件**，这样它可以发出创建和修改代码的指令

就这些。像 Claude Code 这样的生产级智能体有更多能力，包括 `grep`、`bash`、`websearch` 等，但对于我们的目的来说，我们会发现三个工具就足以完成令人惊叹的事情。

## 搭建脚手架

我们从基本的导入和 API 客户端开始。这里我使用的是 OpenAI，但这适用于任何 LLM 提供商：

```python
import inspect
import json
import os

import anthropic
from dotenv import load_dotenv
from pathlib import Path
from typing import Any, Dict, List, Tuple

load_dotenv()

claude_client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
```

一些终端颜色使输出更易读：

```python
YOU_COLOR = "\u001b[94m"
ASSISTANT_COLOR = "\u001b[93m"
RESET_COLOR = "\u001b[0m"
```

还有一个解析文件路径的实用函数（将 `file.py` 变成 `/Users/you/project/file.py`）：

```python
def resolve_abs_path(path_str: str) -> Path:
    """
    file.py -> /Users/you/project/file.py
    """
    path = Path(path_str).expanduser()
    if not path.is_absolute():
        path = (Path.cwd() / path).resolve()
    return path
```

## 实现工具

注意，你应该详细描述工具函数的文档字符串，因为 LLM 会使用它们来推理在对话过程中应该调用哪些工具。下面会详细说明。

### 工具1：读取文件

最简单的工具。接收文件名，返回其内容：

```python
def read_file_tool(filename: str) -> Dict[str, Any]:
    """
    Gets the full content of a file provided by the user.
    :param filename: The name of the file to read.
    :return: The full content of the file.
    """
    full_path = resolve_abs_path(filename)
    print(full_path)
    with open(str(full_path), "r") as f:
        content = f.read()
    return {
        "file_path": str(full_path),
        "content": content
    }
```

我们返回字典是因为 LLM 需要关于发生了什么的结构化上下文。

### 工具2：列出文件

通过列出目录内容来浏览目录：

```python
def list_files_tool(path: str) -> Dict[str, Any]:
    """
    Lists the files in a directory provided by the user.
    :param path: The path to a directory to list files from.
    :return: A list of files in the directory.
    """
    full_path = resolve_abs_path(path)
    all_files = []
    for item in full_path.iterdir():
        all_files.append({
            "filename": item.name,
            "type": "file" if item.is_file() else "dir"
        })
    return {
        "path": str(full_path),
        "files": all_files
    }
```

### 工具3：编辑文件

这是最复杂的工具，但仍然很直接。它处理两种情况：

- 当 `old_str` 为空时**创建新文件**
- 通过找到 `old_str` 并用 `new_str` **替换文本**

```python
def edit_file_tool(path: str, old_str: str, new_str: str) -> Dict[str, Any]:
    """
    Replaces first occurrence of old_str with new_str in file. If old_str is empty,
    create/overwrite file with new_str.
    :param path: The path to the file to edit.
    :param old_str: The string to replace.
    :param new_str: The string to replace with.
    :return: A dictionary with the path to the file and the action taken.
    """
    full_path = resolve_abs_path(path)
    if old_str == "":
        full_path.write_text(new_str, encoding="utf-8")
        return {
            "path": str(full_path),
            "action": "created_file"
        }
    original = full_path.read_text(encoding="utf-8")
    if original.find(old_str) == -1:
        return {
            "path": str(full_path),
            "action": "old_str not found"
        }
    edited = original.replace(old_str, new_str, 1)
    full_path.write_text(edited, encoding="utf-8")
    return {
        "path": str(full_path),
        "action": "edited"
    }
```

这里的约定是：空的 `old_str` 表示"创建这个文件"。否则，查找并替换。真正的 IDE 会在找不到字符串时添加复杂的回退行为，但这个版本可以工作。

## 工具注册表

我们需要一种按名称查找工具的方法：

```python
TOOL_REGISTRY = {
    "read_file": read_file_tool,
    "list_files": list_files_tool,
    "edit_file": edit_file_tool
}
```

## 教 LLM 认识我们的工具

LLM 需要知道存在哪些工具以及如何调用它们。我们从函数签名和文档字符串动态生成这些信息：

```python
def get_tool_str_representation(tool_name: str) -> str:
    tool = TOOL_REGISTRY[tool_name]
    return f"""
    Name: {tool_name}
    Description: {tool.__doc__}
    Signature: {inspect.signature(tool)}
    """

def get_full_system_prompt():
    tool_str_repr = ""
    for tool_name in TOOL_REGISTRY:
        tool_str_repr += "TOOL\n===" + get_tool_str_representation(tool_name)
        tool_str_repr += f"\n{'='*15}\n"
    return SYSTEM_PROMPT.format(tool_list_repr=tool_str_repr)
```

以及系统提示词本身：

```python
SYSTEM_PROMPT = """
You are a coding assistant whose goal it is to help us solve coding tasks.
You have access to a series of tools you can execute. Here are the tools you can execute:

{tool_list_repr}

When you want to use a tool, reply with exactly one line in the format: 'tool: TOOL_NAME({JSON_ARGS})' and nothing else.
Use compact single-line JSON with double quotes. After receiving a tool_result(...) message, continue the task.
If no tool is needed, respond normally.
"""
```

这是关键洞察：我们只是告诉 LLM "这是你的工具，这是调用它们的格式"。LLM 自己想出何时以及如何使用它们。

## 解析工具调用

当 LLM 响应时，我们需要检测它是否要求我们运行工具：

```python
def extract_tool_invocations(text: str) -> List[Tuple[str, Dict[str, Any]]]:
    """
    Return list of (tool_name, args) requested in 'tool: name({...})' lines.
    The parser expects single-line, compact JSON in parentheses.
    """
    invocations = []
    for raw_line in text.splitlines():
        line = raw_line.strip()
        if not line.startswith("tool:"):
            continue
        try:
            after = line[len("tool:"):].strip()
            name, rest = after.split("(", 1)
            name = name.strip()
            if not rest.endswith(")"):
                continue
            json_str = rest[:-1].strip()
            args = json.loads(json_str)
            invocations.append((name, args))
        except Exception:
            continue
    return invocations
```

简单的文本解析。查找以 `tool:` 开头的行，提取函数名和 JSON 参数。

## LLM 调用

API 的简单封装：

```python
def execute_llm_call(conversation: List[Dict[str, str]]):
    system_content = ""
    messages = []

    for msg in conversation:
        if msg["role"] == "system":
            system_content = msg["content"]
        else:
            messages.append(msg)

    response = claude_client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=2000,
        system=system_content,
        messages=messages
    )
    return response.content[0].text
```

## 智能体循环

现在我们把所有东西组合在一起。这就是"魔法"发生的地方：

```python
def run_coding_agent_loop():
    print(get_full_system_prompt())
    conversation = [{
        "role": "system",
        "content": get_full_system_prompt()
    }]
    while True:
        try:
            user_input = input(f"{YOU_COLOR}You:{RESET_COLOR}:")
        except (KeyboardInterrupt, EOFError):
            break
        conversation.append({
            "role": "user",
            "content": user_input.strip()
        })
        while True:
            assistant_response = execute_llm_call(conversation)
            tool_invocations = extract_tool_invocations(assistant_response)
            if not tool_invocations:
                print(f"{ASSISTANT_COLOR}Assistant:{RESET_COLOR}: {assistant_response}")
                conversation.append({
                    "role": "assistant",
                    "content": assistant_response
                })
                break
            for name, args in tool_invocations:
                tool = TOOL_REGISTRY[name]
                resp = ""
                print(name, args)
                if name == "read_file":
                    resp = tool(args.get("filename", "."))
                elif name == "list_files":
                    resp = tool(args.get("path", "."))
                elif name == "edit_file":
                    resp = tool(args.get("path", "."),
                                args.get("old_str", ""),
                                args.get("new_str", ""))
                conversation.append({
                    "role": "user",
                    "content": f"tool_result({json.dumps(resp)})"
                })
```

结构如下：

1. **外层循环**：获取用户输入，添加到对话中
2. **内层循环**：调用 LLM，检查工具调用
   - 如果不需要工具，打印响应并跳出内层循环
   - 如果需要工具，执行它们，将结果添加到对话中，再次循环

内层循环一直继续，直到 LLM 响应时不再请求任何工具。这让智能体可以链式调用多个工具（读取文件，然后编辑它，然后确认编辑）。

## 运行它

```python
if __name__ == "__main__":
    run_coding_agent_loop()
```

现在你可以进行这样的对话：

> **你：** 帮我创建一个叫 hello.py 的新文件，在里面实现 hello world

智能体调用 *edit_file*，参数为 path="hello.py", old_str="", new_str="print('Hello World')"

> **助手：** 完成！创建了包含 hello world 实现的 hello.py。

或者多步交互：

> **你：** 编辑 hello.py，添加一个乘法函数

智能体调用 *read_file* 查看当前内容。智能体调用 *edit_file* 添加函数。

> **助手：** 已在 hello.py 中添加了 multiply 函数。

## 我们构建的 vs 生产工具

这大约是200行代码。像 Claude Code 这样的生产工具还增加了：

- **更好的错误处理**和回退行为
- **流式响应**以获得更好的用户体验
- **更智能的上下文管理**（总结长文件等）
- **更多工具**（运行命令、搜索代码库等）
- **审批工作流**用于破坏性操作

但核心循环？和我们这里构建的完全一样。LLM 决定做什么，你的代码执行它，结果流回来。这就是整个架构。

## 自己试试

[完整源代码](https://shorturl.at/HmMeI)大约200行。换上你喜欢的 LLM 提供商，调整系统提示词，作为练习添加更多工具。你会惊讶于这个简单模式的能力有多强大。
