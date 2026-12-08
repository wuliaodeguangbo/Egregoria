markdown  
# Egregoria

> 以下内容译自原作者 README

Egregoria 是一款受《城市：天际线》启发的城市建造模拟游戏。

它的重点不在于美观的画面，而在于对城市里人和企业的精细模拟。
每个市民和公司都拥有自己的目标与决策逻辑。

https://egregoria.com

## 运行

```bash
git clone https://github.com/Uriopass/Egregoria
cd Egregoria
git lfs pull
cargo run --release
 
 
依赖（Ubuntu）
 
bash  
sudo apt-get install libasound2-dev libudev-dev pkg-config libx11-dev
 
 
项目目标
 
- 模拟城市里的每一个人、每一家企业
- 真实的物流、交通、经济链条
- 支持多人联机，同步城市状态
- 开放的脚本扩展能力
 
技术栈
 
- Rust
- wgpu（渲染）
- egui + yakui（UI）
- mlua（脚本）
 
贡献
 
欢迎提交 issue 和 PR。
如果你想参与开发，可以先看项目里的  CONTRIBUTING.md 。
 