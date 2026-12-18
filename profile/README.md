<p align="center">
  <a href="https://github.com/Open-Mte/mte">
    <img src="https://github.com/Open-Mte/mte/raw/main/resources/icon.png" width="96" height="96" alt="MTE">
  </a>
</p>

<h1 align="center">Open-Mte</h1>

<p align="center">
  我们在开发 <strong>MTE</strong>，一款面向本地项目的轻量原生代码编辑器。
</p>

<p align="center">
  <a href="https://github.com/Open-Mte/mte">项目仓库</a> ·
  <a href="https://github.com/Open-Mte/mte#命令行">从源码运行</a> ·
  <a href="https://github.com/Open-Mte/mte#快捷键">快捷键</a> ·
  <a href="https://github.com/Open-Mte/mte#从源代码构建">构建指南</a>
</p>

## 从浏览代码到检查改动

把项目文件夹拖进 MTE，就可以在同一个窗口里读代码、做修改、查看 Git 差异。

- **浏览文件**　单击文件时，MTE 会复用同一个预览标签页。双击文件或开始编辑，就能保留当前标签页。
- **查找和编辑**　工作区搜索也能找到尚未保存的修改。跳到匹配位置后，可以用多光标同时编辑文件中的多处文本。
- **检查改动**　保存后，在「源代码管理」中分别查看已暂存和未暂存的更改，按需切换并排或行内差异视图。

MTE 用 Go 编写。文件树、编辑器和 Git 差异视图都采用 [MyGo](https://github.com/egoist/mygo) 的原生组件，运行时无需 Node.js 或 WebView。

## 参与 Open-Mte

日常写代码时，有哪一步你希望 MTE 做得更简单？欢迎在 [Discussions](https://github.com/Open-Mte/mte/discussions) 分享具体场景。

遇到问题可以在 [Issues](https://github.com/Open-Mte/mte/issues) 提交复现步骤和预期结果。想动手改进 MTE，可以从[开发指南](https://github.com/Open-Mte/mte#开发)开始。
