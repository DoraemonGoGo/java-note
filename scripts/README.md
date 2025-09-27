# MarkItDown MCP 配置指南

## 问题说明

MarkItDown MCP 在 VS Code 或其他 MCP 客户端中启动时可能遇到 "unrecognized arguments: markitdown-mcp==0.0.1a4" 错误，这是因为版本号被错误地当作程序参数传递。

## 解决方案

### 方案 1：使用批处理包装器（推荐）

在你的 MCP 配置中使用提供的包装器：

```json
{
  "mcpServers": {
    "markitdown": {
      "command": "E:/JavaProjects/java-note/scripts/markitdown-mcp-wrapper.bat",
      "args": []
    }
  }
}
```

### 方案 2：直接使用 uvx（如果支持）

```json
{
  "mcpServers": {
    "markitdown": {
      "command": "uvx",
      "args": ["--from", "markitdown-mcp==0.0.1a4", "markitdown-mcp"]
    }
  }
}
```

### 方案 3：使用 PowerShell 脚本

```json
{
  "mcpServers": {
    "markitdown": {
      "command": "powershell",
      "args": [
        "-NoLogo", "-NoProfile", "-ExecutionPolicy", "Bypass",
        "-File", "E:/JavaProjects/java-note/scripts/start-markitdown.ps1"
      ]
    }
  }
}
```

## ffmpeg 警告处理

如果看到 pydub 关于 ffmpeg 的 RuntimeWarning，可以安装 ffmpeg：

```powershell
# 使用 winget（推荐）
winget install --id Gyan.FFmpeg --source winget

# 或使用 chocolatey
choco install ffmpeg -y
```

安装后重新打开终端验证：
```powershell
ffmpeg -version
```

## 测试

使用包装器测试：
```powershell
E:\JavaProjects\java-note\scripts\markitdown-mcp-wrapper.bat --help
```

应该看到正常的帮助输出而不是错误。

## 文件说明

- `markitdown-mcp-wrapper.bat` - 简单的批处理包装器
- `start-markitdown.ps1` - 功能更全的 PowerShell 启动脚本，包含 ffmpeg 检查