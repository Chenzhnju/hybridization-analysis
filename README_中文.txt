附录 D 精确验证代码与证书

对应论文 Hybrid correlation generation with finite shared randomness，作者为 Zihan Chen、Shengjun Wu 和 Zeng-Bing Chen。

软件版本为 31.2，发布日期为 2026 年 11 月 23 日，证书版本为 Release 31。本次配套更新对应 2026 年 11 月 30 日的 SciPost 稿。LICENSE 采用 MIT，版权署名为上述三位作者。

完整解压后，在含 verify.py 的目录运行以下命令。

    python verify.py --check-integrity
    python verify.py
    python -m unittest discover -v
    python worked_examples.py

需要 Python 3.8 或更高版本，运行时启用断言，依赖均为 Python 标准库。Windows 可以双击 RUN_WINDOWS.cmd 完成计算验证。成功时打印 PASS_EXACT_VERIFICATION，退出码为 0。测试命令执行 23 项回归测试，算例命令最后显示 PASS_WORKED_EXAMPLES。

第一阶段检查式 (D.3) 的三标签 CC 构造、D.1 的见证和 D.2 的标量截止值。第二阶段检查 D.3 的支撑分类与完整覆盖。第三阶段检查 D.4 的局部行界、权重界、D.5 的标量估计和 D.6 的边缘等式。几何约化、平均与积分以及物理协议分类的解析论证见论文。

完整验证包含 49 个支撑轨道、2,744 个全局叶节点、467 个局部叶节点和 16,996 项局部行界，并拒绝 18 个故意设置的无效对照。

每次运行的结果保存在 reports/ 的独立子目录，reports/latest.json 指向最新摘要。随包 reference_reports/ 保存对应 2026 年 11 月 30 日 SciPost 修订稿的参考运行报告。docs/DOCUMENT_VERSIONS.json 记录这份 33 页 SciPost 稿和 11 月 23 日的 20 页 PRA 稿。旧 SciPost 稿与 Word 稿列在历史记录中。

在现有 GitHub 仓库 Chenzhnju/hybridization-analysis 中提交这次稿件配套更新。包内的 README.md、verify.py、certificates/ 和 tests/ 均对应仓库根目录。

包内已包含 .gitignore、.gitattributes 和 .github/workflows/verify.yml。提交时一并包含这些以点开头的文件。所有分发文本统一为 UTF-8、LF 换行。GitHub Actions 配置会在 Windows 和 Ubuntu 上，使用 Python 3.8、3.12、3.14 自动运行上述四项检查。

CITATION.cff 记录 v31.2 的仓库地址和发布日期。若通过 Zenodo 发布软件，使用归档服务签发的版本 DOI。

仓库中的说明或引用信息变动后，先用 git add . 暂存需要发布的文件，再运行 python tools/update_manifest.py 更新 SHA256SUMS，然后重新执行四项检查并提交校验清单。软件或证书改动后还应刷新 reference_reports/ 中的运行证据并记录新版本。

本文参考文献 [24] 引用 v31.2 软件和 Release 31 证书。本次 33 页 SciPost 稿的配套更新以普通 Git 提交发布。详细步骤见 docs/RELEASING.md。
