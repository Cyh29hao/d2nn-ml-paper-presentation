# D²NN｜光学衍射深度神经网络

[公开 PDF](presentation/D2NN_Class_Presentation_GVC_Public.pdf) · [公开 PowerPoint](presentation/D2NN_Class_Presentation_GVC_Public.pptx) · [发布页](https://github.com/Cyh29hao/d2nn-ml-paper-presentation/releases/tag/v1.0.0) · [图片与动画来源](docs/figure-credits.md)

这是 GVC 在机器学习课程中的个人论文阅读与现场分享。汇报约 20 分钟，由我组织和主讲，制作过程中使用了 AI 工具辅助。课件考察 Lin 等在 *Science* 发表的 D²NN 工作，论文中的数值与实物实验均由原论文团队完成。

汇报从传统网络的前向计算讲起，逐步说明自由空间传播与相位调制怎样承担光学计算，以及怎样把离线训练得到的相位转换为可制造的器件。随后对比完整测试集上的数值结果与预选样本的实物验证，并讨论无源传播、系统时延和能耗估算各自的边界。

例如，原论文在完整 MNIST 测试集的数值仿真中得到 **9,175 / 10,000（91.75%）**。另一个实物实验使用 **50 张预选样本**，其中 **44 张**的输出与论文记录的目标类别一致。两组数字的样本条件不同。 [论文 DOI](https://doi.org/10.1126/science.aat8084) · [作者预印本](https://arxiv.org/abs/1804.08711)

## 版本与资料入口

推荐直接使用页首的 GVC 公开版 PDF 或 PPTX，两者对应同一版内容。历史课堂文件仍保留在仓库中；引用原研究时使用论文 DOI，引用本汇报时使用公开发布页。

## English

An independent machine-learning course presentation by **GVC**, based on Lin et al., *Science* (2018). I organized and delivered the talk with AI-assisted preparation. It follows phase modulation and free-space propagation from numerical training through fabrication to optical inference, and explains what the paper's simulation and hardware experiments each measured.

The public edition includes 30 slides, two embedded teaching animations, and a static PDF exported from the same PowerPoint. Teaching diagrams and direct source links stand in for selected publisher and research-group images. [PDF](presentation/D2NN_Class_Presentation_GVC_Public.pdf) · [PPTX](presentation/D2NN_Class_Presentation_GVC_Public.pptx) · [Source notes](docs/figure-credits.md)
