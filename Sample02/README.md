# Sample02 - 可配置菜单系统示例

## 主要功能
1. **动作系统**
   - 基类 `Action` 提供统一接口
   - `ActionManager` 管理动作注册和执行
   - 支持动态添加新动作

2. **菜单配置**
   - 通过 `resources/config/ui_config.json` 配置菜单结构
   - 支持多级菜单
   - 自动生成工具栏按钮