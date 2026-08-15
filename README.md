# DeepSeek-Maid-Whale-Plugin
适用于 DeepSeek Harness GUI 的可爱女仆鲸鱼娘桌宠插件，支持待机、思考、等待、回答完成等状态动画，以及摸头、喂食、亲密度、改名、拖动和 16 向注视。
<img width="273" height="393" alt="image" src="https://github.com/user-attachments/assets/1c5a1913-b639-49c5-b221-7d61da0dff7b" />
![Uploading image.png…]()
下面这段可以直接放进 GitHub 的 README，作为“使用教程”。

## 使用教程

### 一、准备工作

使用本插件前，请确认：

- 已安装 DeepSeek Harness GUI 集成版。
- DeepSeek Harness 已经完全退出。
- 电脑已安装 Git 和 Node.js 22.19 或更高版本。
- 插件路径尽量不要包含中文或空格。

本文假设 DeepSeek Harness 安装在：

```text
D:\DeepSeek Harness
```

如果你的安装位置不同，请自行替换命令中的路径。

---

### 二、下载插件

#### 方法一：从 GitHub 下载 ZIP

1. 点击 GitHub 仓库右上角的 `Code`。
2. 点击 `Download ZIP`。
3. 解压到一个不含空格的目录，例如：

```text
D:\dsh-maid-whale
```

不要直接放在仍然压缩的 ZIP 文件中运行。

#### 方法二：使用 Git 克隆

打开 PowerShell，执行：

```powershell
git clone https://github.com/YOUR_NAME/DeepSeek-Maid-Whale-Plugin.git D:\dsh-maid-whale
```

请将 `YOUR_NAME` 替换成仓库作者的 GitHub 用户名。

---

### 三、安装依赖

在 PowerShell 中执行：

```powershell
cd D:\dsh-maid-whale
npm install
```

等待依赖安装完成。

如果你使用 pnpm，也可以执行：

```powershell
cd D:\dsh-maid-whale
pnpm install
```

---

### 四、安装到 DeepSeek Harness

在同一个 PowerShell 窗口中执行：

```powershell
$env:DSH_HOME = "$env:APPDATA\ai.deepseek.harness.desktop\dsh"

& "D:\DeepSeek Harness\resources\node\node.exe" `
  "D:\DeepSeek Harness\resources\dsh\lib\bin.js" `
  plugin --profile web add "link:D:\dsh-maid-whale"
```

出现类似下面的内容，表示插件已经成功加入：

```text
dependencies:
+ dsh-maid-whale link:D:/dsh-maid-whale
```

注意：部分集成版无法正确处理带空格的插件路径，因此建议使用 `D:\dsh-maid-whale`，不要使用类似下面的路径：

```text
D:\My Plugins\dsh-maid-whale
```

---

### 五、启动和开启鲸鱼娘

1. 完全退出 DeepSeek Harness。
2. 重新启动 DeepSeek Harness。
3. 打开“设置”。
4. 找到 `Pet` 或“宠物”设置卡片。
5. 开启以下选项：

```text
启用宠物：开启
显示宠物：开启
```

默认情况下，鲸鱼娘会显示在窗口右下角。

如果设置页暂时没有中文翻译，可能显示为：

```text
Enable Pet
Show Pet
```

---

### 六、基本操作

#### 摸头

点击鲸鱼娘即可摸头。

摸头会触发气泡反应并增加少量亲密度，但连续点击存在冷却时间。

#### 喂食

将鼠标移到鲸鱼娘身上，打开互动面板，然后点击“喂食”。

喂食会消耗一条小鱼干，并增加亲密度。

#### 修改名字

将鼠标移到鲸鱼娘身上，在互动面板中选择“改名”，输入新名字后确认。

#### 移动位置

按住鲸鱼娘并拖动，即可改变她在窗口中的位置。

移动后的位置会自动保存。

#### 隐藏和召唤

可以在互动面板中隐藏鲸鱼娘。

隐藏后，可通过输入框附近的“召唤鲸鱼娘”按钮重新显示，也可以进入设置页面重新开启“显示宠物”。

---

### 七、动作状态

鲸鱼娘会根据 DeepSeek Harness 的工作状态自动切换动作：

| DeepSeek 状态 | 鲸鱼娘动作 |
|---|---|
| 空闲 | 呼吸、眨眼和轻轻摆尾 |
| 思考 | 专注工作动作 |
| 调用工具 | 向侧面移动或忙碌动作 |
| 等待 | 安静等待、歪头 |
| 回答完成 | 检查结果或跳跃庆祝 |
| 执行失败 | 沮丧、低头 |
| 用户互动 | 招手、眨眼或气泡反馈 |

她还包含 16 个注视方向，可以自然地向不同方向转动眼睛和头部。

---

### 八、调整显示效果

可以在“设置 → Pet”中调整：

- 是否启用宠物
- 是否显示宠物
- 宠物大小
- 距离窗口右侧的位置
- 距离窗口底部的位置
- 宠物名字

推荐配置：

```yaml
pet:
  enabled: true
  visible: true
  size: 160
  right: 24
  bottom: 20
  name: 鲸鱼娘
```

如果觉得鲸鱼娘太大，可以把大小调整为 `120` 至 `140`。

---

### 九、更新插件

如果是通过 Git 克隆安装的，可以执行：

```powershell
cd D:\dsh-maid-whale
git pull
npm install
```

完成后彻底退出并重新启动 DeepSeek Harness。

如果是下载 ZIP 安装的：

1. 下载最新版本。
2. 解压并覆盖旧插件文件。
3. 再次执行 `npm install`。
4. 重启 DeepSeek Harness。

用户名字、亲密度和宠物位置保存在 DSH 用户目录中，正常覆盖插件文件不会清除这些数据。

---

### 十、卸载插件

打开 PowerShell，执行：

```powershell
$env:DSH_HOME = "$env:APPDATA\ai.deepseek.harness.desktop\dsh"

& "D:\DeepSeek Harness\resources\node\node.exe" `
  "D:\DeepSeek Harness\resources\dsh\lib\bin.js" `
  plugin --profile web remove dsh-maid-whale
```

然后重新启动 DeepSeek Harness。

确认不再需要插件后，可以手动删除：

```text
D:\dsh-maid-whale
```

卸载插件不会自动删除宠物的亲密度和设置数据。

---

### 十一、常见问题

#### 设置页面没有 Pet 选项

请依次检查：

1. 是否完全退出并重新启动了 DeepSeek Harness。
2. 安装命令是否出现错误。
3. 插件是否放在不含空格的路径中。
4. 是否执行过 `npm install`。
5. 插件目录中是否存在：

```text
package.json
cordis.patch.yml
lib\index.js
lib\client.js
assets\whale\spritesheet.webp
```

#### 出现“Cannot find package”错误

通常表示插件依赖没有安装。进入插件目录重新执行：

```powershell
cd D:\dsh-maid-whale
npm install
```

然后重新启动 DeepSeek Harness。

#### 安装命令把路径拆成两部分

这是路径包含空格导致的。请把插件移动到：

```text
D:\dsh-maid-whale
```

然后重新安装。

#### 鲸鱼娘出现但没有动画

请检查以下文件是否完整：

```text
D:\dsh-maid-whale\assets\whale\spritesheet.webp
D:\dsh-maid-whale\assets\whale\pet.json
```

也可以按 `Ctrl + F5` 强制刷新界面缓存。

#### 鲸鱼娘消失了

进入“设置 → Pet”，确认：

```text
启用宠物：开启
显示宠物：开启
```

也可以寻找输入框附近的“召唤鲸鱼娘”按钮。
