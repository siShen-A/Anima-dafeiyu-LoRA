# NOTICE / 授权说明

fish_v3 是基于 circlestone-labs/Anima（anima-aesthetic-v1.1）微调的 LoRA 衍生模型。

## 授权

本模型沿用底模授权：CircleStone Labs Non-Commercial License v1.2。
许可原文见同目录 LICENSE-CircleStone.md，或
https://huggingface.co/circlestone-labs/Anima/blob/main/LICENSE.md

本 LoRA 及其任何修改版本仅可用于非商业用途。商业授权需向 CircleStone Labs LLC 申请。

## 必需署名声明（原文照抄，请勿删改）

The CircleStone Model is licensed by CircleStone Labs LLC under the CircleStone Non-Commercial License. Copyright CircleStone Labs LLC.
IN NO EVENT SHALL CIRCLESTONE LABS LLC BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH USE OF THIS MODEL.

## 修改声明

This model is a modified version of the CircleStone Model (a LoRA fine-tune of anima-aesthetic-v1.1).
It is not an official product of CircleStone Labs LLC, and is not endorsed, approved, or validated by CircleStone Labs LLC.

## 训练参数

- 底模：anima-aesthetic-v1.1（Qwen-Image 架构，三件套）
- 数据集：23 张自生成图像
- dim 32 / alpha 16 / 分辨率 768 / 1000 步 / lr 1e-4 / AdamW / bf16 / seed 42

## 用它的产出可以商用

用本模型生成的图片属于 Outputs，底模许可不主张对 Outputs 的所有权，可自行商用；
受限制的是权重本身以及基于它再微调的衍生模型。