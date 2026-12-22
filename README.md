# Secretary Rust Benchmark

独立黑盒测试设施，当前仅有[工作项草案](proposals/issues.zh-CN.md)。尚无可运行的执行器、验收结果或记忆分数。旧 benchmark 仓库保留历史用途。

执行器只有两个能力。通过正常会话提交一个问题，通过授权的 fixture 日志投影读取状态与已发布输出。不得访问 Core 的库、表、文件、进程内对象或管理口。宿主负责隔离、进程生命周期和封存。评分方另设，题解不进入被测域。设施通过验收前不做记忆体系量化评估。

工作项、验收、版本和结论在本仓库管理。[Core #2](https://github.com/ExplodeCode6324/secretary-rust-core/issues/2) 可追踪接口依赖和状态。公开页面仅保留可披露的摘要。B01、B02 是本仓库拟用代号，发布后再绑定实际编号。

## English

Independent black-box infrastructure with [proposed issues](proposals/issues.en.md) only. No runnable executor, acceptance results or memory scores yet. Preserve the old benchmark project for historical work.

The runner has two capabilities. Submit one question through the ordinary session and read state and published output through authorized fixture log projections. No Core libraries, tables, files, in-process objects or administrative access. A separate host isolates, manages processes and archives. A separate evaluator keeps answer keys outside the target. No quantitative memory evaluation until infrastructure acceptance.

This repository owns issues, acceptance, versions and conclusions. [Core #2](https://github.com/ExplodeCode6324/secretary-rust-core/issues/2) may track interface dependencies and status. Only publish cleared summaries. Bind local proposal keys B01 and B02 to real issue numbers after publication.
