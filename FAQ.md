# LaTeX 论文模板常见问题

## 编译错误

在 Overleaf 中使用本模板时，需要注意编译器的选择：

- 请将编译器设置为 XeLaTeX（而非默认的 pdfLaTeX）
- 操作步骤：Overleaf 编辑器顶部左上角的点击 “菜单”，在 Settings 中修改 Complier 为 XeLaTeX。

## 字体配置问题

由于商用字体的限制，Overleaf 模板中的字体文件已被移除。如需使用特定字体(黑体和宋体)，请按以下步骤操作：

1. 获取字体文件
   - 从[项目仓库](https://github.com/1017416696/ncepu-pro-master-thesis)下载 fonts 目录下的字体文件
   - 将字体文件上传至 Overleaf 项目的 fonts 目录
   - 请保持字体文件的原始文件名不变

2. 更新配置文件
   - 打开 `style/nceputhesis.cls` 文件
   - 找到以下代码行并确保内容如下(需要删除代码前的行号)：

```latex
% 定义黑体（你已经成功的配置）
38 \newCJKfontfamily{\heiti}[AutoFakeBold = 3.0,Path = fonts/]{SIMHEI.TTF}

% 用相同方式定义宋体
41 \newCJKfontfamily{\songti}[AutoFakeBold = 3.0,Path = fonts/]{SIMSUN.TTC}

% 设置默认字体为宋体
44 \setCJKmainfont[Path = fonts/]{SIMSUN.TTC}

104 \newCJKfontfamily{\heiti}[AutoFakeBold = 3.0,Path = fonts/]{SIMHEI.TTF}

```