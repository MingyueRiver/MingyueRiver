<h1>手写数字识别</h1>

<p><code>Python</code> &nbsp; <code>PyTorch</code></p>

<h2>怎样让自己拍的数字图片适配模型？</h2>

<p>先把图片转成灰度图，再缩放到 28 × 28 像素。将像素值归一化后，补上批次维度，就得到模型需要的输入。</p>

<p><strong>预处理</strong>　用 Pillow 读取图片，用 torchvision 调整尺寸并归一化。</p>

<p><strong>推理</strong>　加载训练好的参数，切换到评估模式，关闭梯度计算。</p>

<p><strong>展示</strong>　用 Softmax 将十个类别的输出转成概率，标出概率最高的数字。</p>

<h3>可以试试</h3>

<p>把同一个数字分别写在画面中心和边缘，对比两次预测。置信度能反映模型的偏好，但不能保证预测正确。</p>

<a href="../README.md">← 返回主页</a>
