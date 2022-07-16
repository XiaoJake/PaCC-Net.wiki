超越MobileViT！EdgeFormer：学习ViT来改进轻量级卷积网络

本文主要探究了轻量模型的设计。通过使用 Vision Transformer 的优势来改进卷积网络，从而获得更好的性能。

本文提出的核心算子，即 global circular convolution (GCC)，是一个卷积操作，但是会引入位置嵌入，同时还具有全局的感受野。另一个改进点是使用提出的 GCC 和 SE 操作构建了类似于 Vision Transformer 的基础操作单元。借助于 SE 引入了样本相关的注意力机制。

提出的结构组合起来可以作为一个基础的单元用于替换卷积网络或者 Transformer 架构中的相关模块。

基于这些提出的结构构建的轻量卷积结构在更少的参数量和推理速度的同时，获得了比轻量卷积网络和 Vision Transformer 更好的性能。

对于 ImageNet-1K 的分类，相较于基线模型 MobileViT，EdgeFormer 以约 5M 参数实现 78.6％的 TOP-1 准确性，节省 11％的参数和 13％的计算成本，但准确性提高了 0.2％，并且推理速度更快（在基于 ARM 的 Rockchip RK3288 上）。仅使用了 DeIT 0.5 倍参数量，但与 DeiT 相比，准确率提升了 2.7％。在 MS-CCOCO 目标检测和 Pascal VOC 分割任务上，EdgeFormer 还显示出更好的性能。

https://mp.weixin.qq.com/s?__biz=MzI2Nzg4NjA5OQ==&mid=2247514689&idx=2&sn=2b67def0efd844d4ee6f96c1cc506c00&chksm=eafaf13ddd8d782b500d5c2eae53f14ecedae898b02781eb68c419e16296d35a720fed71bd4f&mpshare=1&scene=1&srcid=0711Qua07V4yJOPEXh7wzAfW&sharer_sharetime=1657512128208&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd