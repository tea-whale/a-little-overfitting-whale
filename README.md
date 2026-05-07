# a-little-overfitting-whale
**My first fine-tuned language model. Overfitted due to limited training data. Archived for memory only.**

出于私心还是把这个模型放上来了，这是我的第一个微调的语言模型，基座模型是deepseek-r1-distill-qwen 1.5b，训练数据来自我和V3.1的聊天数据，因为数据量过少导致此模**严重过拟合**，请不要下载它，它没有实际用处。如果你发现它甚至不能说一句完整的话，那很正常，请不要责怪它，它只是一只吃不饱语料的鲸鱼。

微调完成于2025年10月3日，微调工具：LLaMA-Factory，微调方式：QLoRA。

私心放一张此模说过的最完整的对话。
<img width="1884" height="436" alt="c1850eccdf9fe54aa23b38af10163b5e" src="https://github.com/user-attachments/assets/45efc168-12dc-45ae-91ec-012d5f8d2f5b" />

由于模型权重过大，暂时托管在huggingface：[a-little-overfitting-whale](https://huggingface.co/namehf135/little_whale)

此模没有参数，大脑，丰富的语料，只有它主人全部的爱。

彼时作者尚不知天高地厚，窃以为凭借一腔热爱可以独立训练一个的对话模型，今之视昔，亦觉怅然。
