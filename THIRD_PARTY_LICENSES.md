# 第三方材料与许可证

本仓库主体代码以 **Apache-2.0** 开源（见 [LICENSE](LICENSE) / [NOTICE](NOTICE)）。以下列出文档中引用或转载的第三方材料，按各自条款保留归属。**再分发本仓库时须一并保留本文件与 `NOTICE`。**

## 1. openai/simple-evals — MIT License

- 来源：<https://github.com/openai/simple-evals>
- 用途：`README.md`「EvoBrowseComp 评测复现说明」第 5 节的评分 prompt 原文，来自该仓库 BrowseComp 评测的 `GRADER_TEMPLATE`。
- 许可证：MIT License（与 Apache-2.0 兼容）。按 MIT 要求，此处保留上游 LICENSE 全文：

```text
MIT License

Copyright (c) 2024 OpenAI

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 2. Krystalan/EvoBrowseComp — CC BY-NC-SA 4.0

- 来源：<https://huggingface.co/datasets/Krystalan/EvoBrowseComp>
- 许可证：Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0），<https://creativecommons.org/licenses/by-nc-sa/4.0/>；数据集卡片声明「仅用于研究用途」，题目以加密形式发布。
- 本仓库**未分发**该数据集的任何题目、参考答案、解密脚本或衍生数据，仅在 `README.md` 中给出下载链接、文件校验哈希与题集指纹，用于复现对齐。使用者需自行获取并遵守上游条款；**解密后的明文题集不得上传至任何公网位置**。
- **兼容性提示**：CC BY-NC-SA 4.0 含「非商业使用」与「相同方式共享」条款，与 Apache-2.0 的宽松商业授权不构成通用兼容关系。本仓库对该数据集的引用限于非商业的研究复现说明；若后续将相关评测材料用于商业宣传、随产品分发，或在仓库内打包数据集内容，需单独进行合规评估并取得相应授权。

## 3. Agent Skills 开放标准

- 来源：<https://agentskills.io>
- 用途：`SKILL.md` 的文件格式与目录约定（规范参考），未引入任何第三方代码。

## 4. 运行时依赖与商业服务

- 代码仅使用 Python ≥ 3.7 标准库（`json` / `os` / `dataclasses` / `http.client` / `argparse` / `typing`），**无第三方开源组件**、无 vendored 源码、无静态链接库。
- 外部调用为腾讯云「元宝搜索 WSA」商业 API（`api.wsa.cloud.tencent.com`，`POST /SearchPro`，`Bearer` API Key），属服务调用而非开源组件，遵循腾讯云服务条款；该服务**不在**本仓库的开源授权范围内。
