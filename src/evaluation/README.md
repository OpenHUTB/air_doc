# 空地一体实验 · 六模块评分工具

本目录提供空地一体实验的数据格式、评分程序与示例数据：

- `evaluate.py`：生成指标 JSON，并按文档站上传页的同一套规则评分
- `sample_data.json`：20 个指标的示例数据，可直接上传
- `../../test/unit/test_evaluation.py`：单元测试

完整的使用说明（环境、命令、20 个指标定义与阈值、常见问题）见文档站：

- [空地一体实验评分说明](https://openhutb.github.io/air_doc/air_ground_evaluation/)
- [空地一体实验数据上传](https://openhutb.github.io/doc/score/)
- [空地一体 Ubuntu 教程](https://openhutb.github.io/air_doc/air_ground_ubuntu_tutorial/)

快速开始：

```bash
cd src/evaluation
pip install numpy
python evaluate.py                          # 生成 sample_data.json 并评分
python evaluate.py --score sample_data.json # 只给已有 JSON 评分
```
